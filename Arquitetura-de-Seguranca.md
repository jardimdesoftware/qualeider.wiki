# Arquitetura de Segurança

[⬅ Voltar para Documentação de Arquitetura](Documentação-de-Arquitetura)

> Este documento cobre as decisões técnicas de segurança em nível de arquitetura (JWT, hashing, headers, LGPD). Para práticas de codificação segura do dia a dia, veja o [🔒 Guia de Boas Práticas de Desenvolvimento Seguro](🔒-Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro).

---

## 8.3 Segurança e Proteção {#seguranca_protecao}

O QuaLeiDer implementa múltiplas camadas de segurança para proteger dados sensíveis (senhas, emails, dados de produção) e garantir conformidade com a LGPD.

### Autenticação JWT (Stateless)

**Algoritmo:** HS256 (HMAC-SHA256)  
**Expiração:** 24 horas  
**Secret:** Armazenado em variável de ambiente `JWT_SECRET`

**Estrutura do Token:**

```typescript
// Payload (não criptografado, apenas assinado)
{
  "sub": 42,                      // userId (subject)
  "email": "produtor@example.com",
  "associationId": 1,             // null se não vinculado
  "iat": 1700000000,              // issued at (timestamp)
  "exp": 1700086400               // expires (24h após iat)
}

// Header
{
  "alg": "HS256",
  "typ": "JWT"
}

// Signature (HMAC-SHA256)
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  JWT_SECRET
)
```

**Exemplo de Código (Geração):**

```typescript
// src/auth/auth.service.ts
@Injectable()
export class AuthService {
  async login(user: any) {
    const payload = {
      email: user.email,
      sub: user.id,
      associationId: user.associationId,
    };

    return {
      access_token: this.jwtService.sign(payload),
    };
  }
}
```

**Exemplo de Código (Validação):**

```typescript
// src/auth/jwt.strategy.ts
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private configService: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.get("JWT_SECRET"),
    });
  }

  async validate(payload: any) {
    return {
      userId: payload.sub,
      email: payload.email,
      associationId: payload.associationId,
    };
  }
}
```

**Características:**

- ✅ **Stateless:** Servidor não armazena sessão (escalabilidade horizontal)
- ✅ **Self-contained:** Todas informações no token (sem query ao DB)
- ❌ **Revogação:** Impossível revogar token antes de expirar (trade-off aceito)
- ⚠️ **Mitigação:** Expiração curta (24h) + blacklist opcional (Redis) para casos críticos

---

### Hashing de Senhas (bcrypt)

**Algoritmo:** bcrypt  
**Rounds:** 10-12 (configurável, projeto usa ambos dependendo do contexto)  
**Salt:** Gerado automaticamente por bcrypt

**Por que bcrypt?**

- Algoritmo adaptativo (aumenta rounds conforme hardware evolui)
- Salt único por senha (previne rainbow tables)
- Comparação em tempo constante (previne timing attacks)

**Exemplo de Código Real (Hashing - UsersService):**

> **Nota:** Service usa Repository (não acessa Prisma diretamente)

```typescript
// src/application/services/users/users.service.ts
import { IHashService } from '@/application/ports/hash.service';
import { IUserRepository } from '@/domain/repositories/user.repository';
import { BCRYPT_ROUNDS_USER_CREATION } from '@/common/constants/security.constants';

@Injectable()
export class UsersService {
  private readonly logger = new Logger(UsersService.name);

  constructor(
    @Inject(IUserRepository) private readonly userRepository: IUserRepository,
    @Inject(IHashService) private readonly hashService: IHashService,
  ) {}

  
  async create(createUserDto: CreateUserDto) {
    const { password, ...rest } = createUserDto;

    const hashedPassword = await this.hashPasswordIfNeeded(password);

    const user = await this.userRepository.create({
      ...rest,
      password: hashedPassword!,
    });

    this.logger.log(`Usuário criado: ${user.email} (ID: ${user.id})`);
    return this.removePassword(user);
  }

  /**
   * Remove o campo password do objeto retornado (se existir), para evitar vazamento.
   */
 private removePassword<T>(entity: T): Omit<T, 'password'> {
    if (entity && typeof entity === 'object' && 'password' in entity) {
      const { password, ...rest } = entity as any;
      return rest;
    }
    return entity as Omit<T, 'password'>;
  }
}
```

**Exemplo de Código Real (Validação - AuthService):**

```typescript
// src/auth/auth.service.ts
import * as bcrypt from "bcryptjs";

@Injectable()
export class AuthService {
  private readonly logger = new Logger(AuthService.name);

  constructor(
    @Inject(IUserRepository) private userRepository: IUserRepository,
    private jwtService: JwtService,
    private mailService: MailService,
    @Inject(IHashService) private hashService: IHashService,
  ) {}

  async validateUser(email: string, password: string): Promise<any> {
    const user = await this.userRepository.findByEmail(email);

    if (user && (await this.hashService.compare(password, user.password))) {
      const { password, ...result } = user;
      return result;
    }

    throw new UnauthorizedException('Credenciais inválidas.');
  }

  async login(user: any) {
    const payload = {
      email: user.email,
      sub: user.id,
      associationId: user.associationId,
    };

    return {
      access_token: this.jwtService.sign(payload),
    };
  }
}
```

**Exemplo de Código Real (Reset de Senha - 12 rounds):**

```typescript
// src/auth/auth.service.ts
async resetPassword(
    email: string,
    token: string,
    newPassword: string,
  ): Promise<boolean> {
    await this.validateResetToken(email, token);

    const user = await this.userRepository.findByEmail(email);

    const hashedPassword = await this.hashService.hash(
      newPassword,
      BCRYPT_ROUNDS_RESET_PASSWORD,
    );
    await this.userRepository.update(user.id, {
      password: hashedPassword,
      resetToken: null,
      resetTokenExpiry: null,
    });

    this.logger.log(`Senha redefinida para ${email}`);

    return true;
  }
```

**Diferença entre 10 e 12 rounds:**

| Rounds | Iterações | Tempo de Hash | Uso no Projeto                              |
| ------ | --------- | ------------- | ------------------------------------------- |
| 10     | 1.024     | ~100ms        | Criação de usuário (UsersService)           |
| 12     | 4.096     | ~200ms        | Reset de senha (AuthService) - mais crítico |

**Impacto de Performance:**

- **Tempo de hashing (10 rounds):** ~100ms
- **Tempo de hashing (12 rounds):** ~200ms (intencional para dificultar brute-force)
- **Tempo de login:** ~100-200ms (aceitável para segurança)
- **Trade-off:** Segurança > Performance

**Características de Segurança:**

- ✅ **Salt único:** Cada senha tem salt diferente (gerado automaticamente)
- ✅ **Tempo constante:** `hashService.compare()` não vaza informações via timing
- ✅ **Custo adaptativo:** Pode aumentar rounds no futuro sem quebrar hashes antigos
- ✅ **Resistente a GPU:** bcrypt usa muita memória (dificulta ataques com GPU)

---

### Centralização de Constantes de Segurança

Para evitar "números mágicos" espalhados pelo código e facilitar manutenção, todas as constantes de segurança foram centralizadas em um arquivo único.

**Arquivo de Constantes:**

```typescript
// src/common/constants/security.constants.ts

export const BCRYPT_ROUNDS_USER_CREATION = 10;
export const BCRYPT_ROUNDS_RESET_PASSWORD = 12;
export const RESET_TOKEN_MIN_VALUE = 100000;
export const RESET_TOKEN_MAX_VALUE = 900000;
export const RESET_TOKEN_EXPIRY_MINUTES = 15;
```

**Benefícios da Centralização:**

| Benefício                  | Descrição                                                               |
| -------------------------- | ----------------------------------------------------------------------- |
| **Single Source of Truth** | Todas constantes em um único arquivo                                    |
| **Documentação Clara**     | JSDoc explica propósito e uso de cada constante                         |
| **Manutenção Fácil**       | Alterar rounds em 1 lugar afeta todo o projeto                          |
| **Consistência**           | User e Association usam mesma constante (10 rounds)                     |
| **Rastreabilidade**        | Comentários indicam onde cada constante é usada                         |
| **Semântica**              | Nomes descritivos evitam confusão (`USER_CREATION` vs `RESET_PASSWORD`) |

**Tabela de Uso:**

| Constante                      | Valor  | Usado Em                                           |
| ------------------------------ | ------ | -------------------------------------------------- |
| `BCRYPT_ROUNDS_USER_CREATION`  | 10     | UsersService, AssociationsService                  |
| `BCRYPT_ROUNDS_RESET_PASSWORD` | 12     | AuthService.resetPassword()                        |
| `RESET_TOKEN_MIN_VALUE`        | 100000 | AuthService.forgotPassword()                       |
| `RESET_TOKEN_MAX_VALUE`        | 900000 | AuthService.forgotPassword()                       |
| `RESET_TOKEN_EXPIRY_MINUTES`   | 15     | AuthService.forgotPassword(), validateResetToken() |

---

### Validação de Entrada (class-validator)

Todas as entradas HTTP são validadas na **borda do sistema** (Controllers) via DTOs com decorators do `class-validator`.

**Código Real (CreateUserDto):**

```typescript
// backend/src/application/dtos/users/create-user.dto.ts
export class CreateUserDto {
  @ApiProperty({ description: 'Nome do usuário', example: 'Silva Santos' })
  @IsNotEmpty({ message: 'O nome não pode ser vazio.' })
  @IsString({ message: 'O nome deve ser uma string.' })
  @Length(3, 255, { message: 'O nome deve ter entre 3 e 255 caracteres.' })
  name!: string;

  @ApiProperty({
    description: 'Email do usuário',
    example: 'silva.santos@example.com',
  })
  @IsNotEmpty({ message: 'O email não pode ser vazio.' })
  @IsEmail({}, { message: 'O email fornecido não é válido.' })
  @Transform(({ value }) => value?.toLowerCase().trim())
  email!: string;

  @ApiProperty({ description: 'Senha do usuário', example: 'Leite@123' })
  @IsNotEmpty({ message: 'A senha não pode ser vazia.' })
  @IsString()
  @MinLength(8, { message: 'A senha deve ter no mínimo 8 caracteres.' })
  // [BR-003] Validação de Senha
  @Matches(
    /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]+$/,
    {
      message:
        'A senha deve conter pelo menos uma letra maiúscula, uma minúscula, um número e um caractere especial (@$!%*?&).',
    },
  )
  password!: string;

```

**Nota:** O projeto usa `ValidationPipe` em nível de controller com `transform: true` para converter tipos automaticamente.

**Benefícios:**

- ✅ Valida antes de chegar ao Service (fail-fast)
- ✅ Previne SQL Injection, XSS, buffer overflow
- ✅ Mensagens de erro padronizadas
- ✅ Documentação automática (Swagger lê decorators)

**Exemplo de Resposta de Erro (400 Bad Request):**

```json
{
  "statusCode": 400,
  "message": [
    "Email inválido",
    "Senha deve ter no mínimo 8 caracteres",
    "Senha deve conter pelo menos 1 letra maiúscula e 1 número"
  ],
  "error": "Bad Request"
}
```

---

### Proteção Contra Ataques

#### **1. SQL Injection**

**Proteção:** Prisma ORM com **prepared statements** automáticos

```typescript
// VULNERÁVEL (SQL raw com concatenação)
const email = req.body.email; // "admin@example.com' OR '1'='1"
const query = `SELECT * FROM users WHERE email = '${email}'`; // SQL Injection!

// SEGURO (IUserRepository com parameterização automática)
const user = await this.userRepository.findByEmail(dto.email);

// SQL gerado:
// SELECT * FROM "User" WHERE "email" = $1
// Parâmetros: ['admin@example.com\' OR \'1\'=\'1']
```

#### **2. XSS (Cross-Site Scripting)**

**Proteção:** DTOs com `class-validator` + sanitização automática

```typescript
// Payload malicioso
const maliciousInput = '<script>alert("XSS")</script>';

// DTO rejeita HTML tags via @IsString + whitelist
@IsString()
@IsNotEmpty()
name: string; // Aceita apenas strings seguras

// class-transformer sanitiza automaticamente
// Resultado armazenado: "&lt;script&gt;alert(\"XSS\")&lt;/script&gt;"
```

#### **3. CSRF (Cross-Site Request Forgery)**

**Proteção:** CORS restritivo + SameSite cookies (futuro)

```typescript
// src/main.ts
app.enableCors({
  origin: ["https://qualeider.com", "http://localhost:3001"], // Whitelist
  credentials: true,
  methods: ["GET", "POST", "PUT", "DELETE", "PATCH"],
});
```


### **3. Rate Limiting: Proteção Contra Abuso**

O sistema implementa **rate limiting** usando `@nestjs/throttler` para prevenir:
- **Ataques de força bruta** em endpoints de autenticação
- **Criação massiva de recursos** (spam de usuários, associações, convites)
- **DoS (Denial of Service)** por sobrecarga intencional da API

![Fluxo de Rate Limiting](https://raw.githubusercontent.com/jardimdesoftware/qualeider/main/images/rate-limiting.png)

**Configuração Global:**
```typescript
// src/common/throttler/throttler.config.ts
export const THROTTLE_TTL = {
  SHORT: getTTL(60),    // 60s em prod, 2s em test
  LONG: getTTL(300),    // 300s em prod, 2s em test
};
ThrottlerModule.forRoot([
  {
    ttl: THROTTLE_TTL.SHORT,
    limit: 10
  },
  {
    ttl: THROTTLE_TTL.LONG,
    limit: 10
  }
])
```

**Limites Personalizados por Endpoint:**

| Endpoint | Limite | Janela (TTL) | Justificativa |
| --- | --- | --- | --- |
| `POST /auth/login` | 3 requisições | 60s | Prevenir brute force de credenciais |
| `POST /auth/forgot-password` | 3 requisições | 300s | Prevenir spam de emails |
| `POST /auth/reset-password` | 3 requisições | 300s | Prevenir adivinhação de tokens |
| `POST /users` | 5 requisições | 300s | Prevenir criação massiva de contas |
| `POST /associations` | 5 requisições | 300s | Prevenir criação massiva de associações |
| `POST /notifications/send` | 5 requisições | 300s | Prevenir spam de notificações |
| `POST /invites/...` | 10 requisições | 300s | Limitar envio de convites |
| Demais rotas | 10 requisições | 60s | Limite padrão global |

**Resposta ao Exceder Limite:**
```json
{
  "statusCode": 429,
  "message": "ThrottlerException: Too Many Requests"
}
```

**Headers HTTP Retornados:**
- `X-RateLimit-Limit`: Limite máximo configurado
- `X-RateLimit-Remaining`: Requisições restantes
- `X-RateLimit-Reset`: Timestamp de reset Unix
- `Retry-After`: Tempo em segundos para próxima tentativa

---

**Como os testes são afetados?**

Para garantir que nossos testes E2E rodem com velocidade máxima sem serem bloqueados falsamente pelo Rate Limiter (erro 429), implementamos uma estratégia de "Passe VIP".

**Problema**

O Rate Limiter padrão do NestJS (ThrottlerGuard) bloqueia IPs que fazem muitas requisições em pouco tempo. Como os testes E2E executam centenas de requisições por segundo (CRUDs de usuários, login, etc.), eles eram bloqueados constantemente, gerando falhas falsas.

**Solução**

Substituímos o guardião padrão pelo AppThrottlerGuard. Ele possui uma "porta dos fundos" segura que só funciona em ambiente de testes.

![Teste de Rate Limiting](https://raw.githubusercontent.com/jardimdesoftware/qualeider/main/images/rate-limiting-e2e.png)

**Como utilizar nos Testes**

A classe `TestApp` fornece dois métodos para fazer requisições. Escolha o correto baseando-se no que você quer testar.

**1. Para Testes Funcionais (CRUDs, Fluxos de Negócio)**

Use `.request()`.

Este método injeta automaticamente o "Passe VIP". Use para 99% dos testes.

```typescript
// ✅ Nunca será bloqueado, ideal para testar lógica de negócio
it('deve criar usuário', async () => {
  await testApp.request().post('/users').send(data).expect(201);
});
```

**2. Para Testar o Próprio Rate Limit**

Use `.throttledRequest()`.

Este método envia a requisição "crua", sem o header VIP. O Guardião irá contar essa requisição e bloqueá-la se passar do limite.

```typescript
// 🛡️ Será bloqueado se exceder o limite
it('deve bloquear spam', async () => {
  for(let i=0; i<10; i++) {
     await testApp.throttledRequest().post('/login').send(data);
  }
  await testApp.throttledRequest().post('/login').expect(429); // Bloqueado!
});
```

### Headers de Segurança

**Implementado:** Helmet e remoção do header X-Powered-By

O projeto usa Helmet para aplicar headers de segurança e o servidor foi configurado para não expor a tecnologia usada (removido `X-Powered-By`).

```typescript
// backend/src/presentation/main.ts
import helmet from "helmet";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.use(
    helmet({
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          // Swagger precisa de 'unsafe-inline' e 'unsafe-eval' para funcionar corretamente
          scriptSrc: ["'self'", "'unsafe-inline'", "'unsafe-eval'"],
          styleSrc: ["'self'", "'unsafe-inline'"],
          imgSrc: ["'self'", "data:", "https:"],
        },
      },
    })
  );
}
```

Headers aplicados:

- `Strict-Transport-Security`: Força HTTPS
- `X-Content-Type-Options: nosniff`: Previne MIME sniffing
- `X-Frame-Options: DENY`: Previne clickjacking
- `Content-Security-Policy`: Restringe recursos carregados

### Conformidade LGPD

**Lei 13.709/2018 - Lei Geral de Proteção de Dados**

#### **1. Dados Sensíveis Armazenados**

| Dado  | Categoria | Proteção                      |
| ----- | --------- | ----------------------------- |
| Email | PII       | Criptografia em repouso (TDE) |
| Senha | Sensível  | bcrypt 12 rounds              |
| Nome  | PII       | Criptografia em repouso       |
| CPF   | Sensível  | Mascaramento em logs          |

#### **2. Sanitização de Logs**

![Sanitização de logs](https://raw.githubusercontent.com/jardimdesoftware/qualeider/main/images/log-sanitization.png)

Estratégia de Sanitização: Utilizamos o winston com um Custom Formatter para garantir a conformidade com a LGPD e segurança da informação. A sanitização ocorre em memória antes do flush para o stdout ou arquivos.

**Codigo real:**

```typescript
// src/common/logger.config.ts
export const sanitizeData = (data: any): any => {
  if (!data) return data;

  if (typeof data === "object") {
    if (Array.isArray(data)) {
      return data.map((item) => sanitizeData(item));
    }

    const sanitized = { ...data };
    for (const key in sanitized) {
      if (SENSITIVE_KEYS.includes(key)) {
        sanitized[key] = "***[REDACTED]***";
      } else {
        sanitized[key] = sanitizeData(sanitized[key]); // Recursão
      }
    }
    return sanitized;
  }

  return data;
};

const sanitizerFormat = winston.format((info) => {
  //implementação
  return info;
});
```

Extensibilidade: Para adicionar novas chaves à lista de bloqueio, edite o arquivo constant: src/common/logger/sensitive-keys.ts.

#### **3. Direito ao Esquecimento**

**Implementação:** Soft delete + anonimização

```typescript
// src/users/users.service.ts
async softDelete(userId: number) {
  return this.prisma.user.update({
    where: { id: userId },
    data: {
      email: `deleted_${userId}@qualeider.com`,
      name: 'Usuário Deletado',
      password: crypto.randomBytes(32).toString('hex'),
      resetPasswordToken: null,
      isActive: false,
    },
  });
}
```

---

