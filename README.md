## Olá, eu sou o Thiago Motta 👋

**Automação e dados com Python · SQL · APIs REST** — Rio de Janeiro, Brasil

- Trabalho na operação global da FedEx automatizando rotinas com Python, coletando dados de inventário de ativos via SNMP e analisando dados de chamados para encontrar causas raiz.
- Nos projetos pessoais, gosto de pegar **dados públicos bagunçados** e transformá-los em algo confiável: parsing defensivo, normalização, validação e testes.
- Também desenvolvo para Android (Kotlin + Jetpack Compose) e para a web.
- Bacharel em Sistemas de Informação.

---

### 🛠️ Stack

<p>
  <img src="https://skillicons.dev/icons?i=py,postgres,linux,docker,git,kotlin,js,cloudflare&perline=8" alt="Python, PostgreSQL, Linux, Docker, Git, Kotlin, JavaScript, Cloudflare" />
</p>

| Área | Tecnologias |
|---|---|
| **Dados e automação** | Python (requests, Pandas, Selenium), SQL, PostgreSQL, JSON, APIs REST |
| **Infra e operação** | Linux, Shell Script, Docker, Git, redes TCP/IP, SNMP, Windows Server |
| **Mobile e web** | Kotlin, Jetpack Compose, Coroutines, JavaScript, Cloudflare Workers |

---

### 🚀 Projetos

#### 🚌 [RioBus RJ](https://github.com/tmotta-tech/riobus-rj-app) — dados de GPS em tempo real do transporte do Rio

Consome os feeds abertos da Prefeitura (ônibus municipais, BRT e GTFS) e transforma dados inconsistentes num modelo limpo e confiável.

- **Ingestão defensiva:** extrai JSON válido de respostas com lixo antes do payload e normaliza vírgula decimal, epoch em string e coordenadas fora do Rio.
- **Qualidade e frescor do dado:** cada fonte reporta `fresh`, `empty`, `stale` ou `error`, e a expiração usa a hora de chegada, não o timestamp defasado do GPS.
- **Volume:** o GTFS estático (~25 MB) é lido em streaming e persistido com escrita atômica e manifesto.
- **124 testes unitários + CI.**

`Kotlin` `Jetpack Compose` `Coroutines` `GTFS` `Dados abertos`

#### 🔒 [Favoritos Seguros](https://github.com/tmotta-tech/favoritos-seguros-extension)

Extensão Chrome (Manifest V3) para gerenciar favoritos, com criptografia AES-256-GCM local (Web Crypto API) antes do backup no Google Drive via OAuth2.

`JavaScript` `Manifest V3` `AES-256` `OAuth2`

#### 💰 [Finance App](https://github.com/tmotta-tech/finance-app)

App Android de finanças pessoais (parcelas e devedores) com backup no Google Drive.

`Kotlin` `Jetpack Compose` `Material Design 3` `Google Drive API`

---

📫 Vamos conversar pelo [LinkedIn](https://www.linkedin.com/in/thiagottcosta).
