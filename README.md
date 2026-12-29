# Cobrança bancária com NFS-e automática · Arquitetura

> Sistema da Contabilidade Santa Catarina (projeto da 2J Tech) que automatiza o ciclo mensal de cobrança e faturamento: do contrato à nota fiscal, sem trabalho manual. Em produção.

**Estudo de caso completo, com telas:** [antonio-junior.vercel.app/projetos/honorarios-contabeis](https://antonio-junior.vercel.app/projetos/honorarios-contabeis)
**Portfólio:** [antonio-junior.vercel.app](https://antonio-junior.vercel.app)

O código-fonte é privado. Este repositório documenta a arquitetura, a integração bancária e o raciocínio por trás das decisões.

---

## O problema

Todo mês o escritório emitia boletos, conferia pagamentos e emitia notas fiscais à mão, cliente por cliente. Erros de baixa e notas esquecidas eram comuns.

## O que foi construído

O ciclo inteiro ficou automático:

**contrato assinado → cobrança da competência → boleto com Pix → pagamento → confirmação no banco → NFS-e emitida sozinha**

---

## Visão geral

```mermaid
flowchart LR
    U["Equipe do escritório"] --> T["Traefik<br/>HTTPS (Let's Encrypt)"]
    T --> FE["Front-end TanStack<br/>competência e pendências"]
    T --> API["API Fastify<br/>JWT, rate limit, Zod"]
    API --> DB[("PostgreSQL<br/>Prisma + auditoria")]
    API --> RD[("Redis<br/>apoio aos jobs")]
    API -- "mTLS + OAuth2" --> ITAU["API do Itaú<br/>boleto com Pix"]
    API --> CORA["Cora<br/>segundo banco"]
    API --> FOCUS["Focus NFe<br/>NFS-e"]
    ITAU -- "webhook" --> API
    JOBS["Jobs agendados<br/>conciliação, alertas, backup"] --> API
    JOBS --> GD["Google Drive<br/>backup"]
```

## Do pagamento à nota fiscal

```mermaid
sequenceDiagram
    participant B as Itaú
    participant A as API
    participant D as PostgreSQL
    participant N as Focus NFe
    B->>A: webhook "boleto pago"
    Note over A: o webhook só dispara a verificação,<br/>não é tratado como verdade
    A->>B: consulta autenticada (mTLS + OAuth2)
    B-->>A: status real do boleto
    alt pago de verdade
        A->>D: baixa da cobrança + registro de auditoria
        A->>N: emite NFS-e da competência
        N-->>A: nota autorizada
        A->>D: vincula a nota à cobrança
    else falha na emissão
        A->>D: vai para a fila de pendências
        Note over A,D: reprocessada depois por um job
    end
```

---

## Decisões de arquitetura e por que tomei cada uma

### 1. mTLS com o banco
**Contexto:** a API de cobrança do Itaú exige certificado de cliente, além do OAuth2.
**Decisão:** toda chamada ao Itaú sai por um agente HTTPS configurado com o certificado do cliente. O token OAuth2 fica em cache e é renovado um minuto antes de expirar.
**Por quê:** o agente único evita espalhar a configuração do certificado pelo código, e o cache poupa uma ida ao servidor de autenticação a cada chamada, sem arriscar uma requisição com token vencido.

### 2. Webhook é gatilho, não verdade
**Decisão:** a notificação do banco só dispara uma consulta direta e autenticada à API do Itaú. A baixa vale pelo que o banco responde.
**Por quê:** qualquer um que descubra a URL do webhook poderia mandar um "pagamento confirmado" falso. Confirmando na fonte, um webhook forjado não gera baixa nem nota.

### 3. A nota nasce do pagamento
**Decisão:** não existe emissão em lote. A NFS-e é emitida quando o pagamento é confirmado. Se a emissão falhar, a cobrança vai para uma fila de pendências com reprocessamento.
**Por quê:** nota emitida sem pagamento gera imposto sobre dinheiro que não entrou. E uma falha da prefeitura ou do provedor não pode se perder em silêncio.

### 4. Baixa manual só com justificativa
**Decisão:** a equipe pode dar baixa à mão, mas precisa justificar, e isso fica na trilha de auditoria.
**Por quê:** exceções existem (pagamento em dinheiro, acordo), mas num sistema financeiro toda exceção precisa de dono e motivo.

### 5. Jobs de conciliação
**Decisão:** rotinas agendadas conciliam cobranças e notas, avisam alvarás e certificados perto de vencer e fazem o backup no Google Drive.
**Por quê:** o webhook pode não chegar. A conciliação periódica garante que nada fica para trás mesmo assim.

### 6. Assinatura digital de documentos
**Decisão:** contratos em PDF assinados com certificado A1 (PKCS#12) direto pelo sistema.

---

## Stack

**Back-end:** Fastify, TypeScript, Prisma, Zod, JWT
**Front-end:** TanStack
**Dados:** PostgreSQL, Redis
**Integrações:** API do Itaú (mTLS + OAuth2), Cora, Focus NFe, Google Drive
**Infra:** Docker Compose, Traefik, VPS Linux
**Qualidade:** 49 arquivos de teste cobrindo integração bancária, webhook e regras fiscais

## Meu papel

Desenvolvedor, QA e DevOps. Desenvolvi o back-end, a integração bancária e a cadeia de certificados, testei o fluxo inteiro, configurei a VPS com Docker, escrevi o Docker Compose de produção e fiz o deploy. O protótipo inicial da interface foi feito no Lovable por outro desenvolvedor; a partir dele, o resto foi comigo.

---

**Antonio Junior dos Santos** · Desenvolvedor Back-end e AI Engineer · Itajaí, SC
[Portfólio](https://antonio-junior.vercel.app) · [GitHub](https://github.com/Antonio-JDev) · [WhatsApp](https://wa.me/5547996362471)
