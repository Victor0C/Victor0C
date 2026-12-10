<h1 align="center">Olá, eu sou o Victor Hugo 👋</h1>

<p align="center">
  <b>Desenvolvedor Full Stack</b> · PHP/Laravel · Vue · React · Node.js · TypeScript<br>
  Pagamentos, integrações e performance de banco de dados
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/victorhugooc"><img src="https://img.shields.io/badge/LinkedIn-victorhugooc-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Bahia-Brasil-009C3B?style=flat" alt="Bahia, Brasil">
  <img src="https://img.shields.io/badge/Ingl%C3%AAs-avan%C3%A7ado-555?style=flat" alt="Inglês avançado">
</p>

---

### Sobre mim

São cerca de 2 anos e meio colocando sistemas em produção, e a maior parte da minha experiência está em sistemas de pagamento: checkout de assinaturas, cobrança recorrente, retentativas e conciliação, em fluxos com cerca de **12 mil cobranças pagas por mês**.

Tenho bastante estrada com integrações (gateways, NF-e, ERPs, e-commerce, frete, CRM e plataformas de anúncios) e com investigação de causa raiz em produção, cruzando código, banco, logs e histórico do Git até achar o que realmente quebrou.

Meu jeito de trabalhar é medir antes de mexer: ler o slow log, comparar o antes e o depois, e só subir a mudança quando um teste prova que o resultado continua o mesmo.

### Alguns resultados

- ⚡ **Performance de MySQL:** consultas críticas que levavam segundos passaram a levar milissegundos (uma delas de **7,2 s para menos de 1 ms**), com índices validados por testes de equivalência.
- 🧠 **Cache que atrapalhava:** um cache que deixava as consultas mais lentas foi medido e removido. O tempo caiu cerca de **40%** e a memória passou de **mais de 4 GB para cerca de 20 MB**, com **0 diferenças** em mais de 23 mil itens comparados.
- 💳 **Pagamentos sem cobrança duplicada:** locks, chaves de idempotência, filas e webhooks com retentativa e tratamento de falhas (Redis, Horizon, Supervisor).
- 🧾 **Fluxos fiscais resilientes:** diagnóstico de falhas de comunicação com a SEFAZ na emissão de NF-e, retransmissão segura dos XMLs assinados e tratamento de erros nos fluxos de devolução.
- 🔁 **Deploy coordenado:** um fluxo de regularização de pagamentos levado para produção em 8 serviços, com testes de equivalência entre a versão antiga e a nova.

### Stack

**Back-end**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python_(scripts)-3776AB?style=flat&logo=python&logoColor=white)

**Front-end**

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat&logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Twig](https://img.shields.io/badge/Twig-6C8E23?style=flat&logo=symfony&logoColor=white)

**Dados e infraestrutura**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

### Integrações em que já trabalhei

<table>
  <tr>
    <td><b>Pagamentos</b></td>
    <td>
      <img src="assets/integracoes/erede.png" width="32" height="32" alt="e.Rede" title="e.Rede">&nbsp;
      <img src="assets/integracoes/pagarme.png" width="32" height="32" alt="Pagar.me (cartão e PIX)" title="Pagar.me (cartão e PIX)">&nbsp;
      <img src="assets/integracoes/getnet.png" width="32" height="32" alt="Getnet" title="Getnet">
    </td>
  </tr>
  <tr>
    <td><b>Fiscal e ERP</b></td>
    <td>
      <img src="assets/integracoes/sefaz.png" width="32" height="32" alt="SEFAZ (NF-e)" title="SEFAZ (NF-e)">&nbsp;
      <img src="assets/integracoes/bling.png" width="32" height="32" alt="Bling" title="Bling">&nbsp;
      <img src="assets/integracoes/omie.png" width="32" height="32" alt="Omie" title="Omie">
    </td>
  </tr>
  <tr>
    <td><b>E-commerce</b></td>
    <td>
      <img src="assets/integracoes/magento.svg" width="32" height="32" alt="Magento" title="Magento">&nbsp;
      <img src="assets/integracoes/nuvemshop.png" width="32" height="32" alt="Nuvemshop" title="Nuvemshop">
    </td>
  </tr>
  <tr>
    <td><b>Frete</b></td>
    <td>
      <img src="assets/integracoes/correios.png" width="32" height="32" alt="Correios" title="Correios">&nbsp;
      <img src="assets/integracoes/mandae.png" width="32" height="32" alt="Mandaê" title="Mandaê">&nbsp;
      <img src="assets/integracoes/melhorenvio.png" width="32" height="32" alt="Melhor Envio" title="Melhor Envio">
    </td>
  </tr>
  <tr>
    <td><b>Atendimento e CRM</b></td>
    <td>
      <img src="assets/integracoes/whatsapp.png" width="32" height="32" alt="WhatsApp" title="WhatsApp">&nbsp;
      <img src="assets/integracoes/twilio.png" width="32" height="32" alt="Twilio" title="Twilio">&nbsp;
      <img src="assets/integracoes/kommo.png" width="32" height="32" alt="Kommo" title="Kommo">
    </td>
  </tr>
  <tr>
    <td><b>Marketing e conversões</b></td>
    <td>
      <img src="assets/integracoes/meta.png" width="32" height="32" alt="Meta Ads e Conversions API" title="Meta Ads e Conversions API">&nbsp;
      <img src="assets/integracoes/googleads.png" width="32" height="32" alt="Google Ads" title="Google Ads">&nbsp;
      <img src="assets/integracoes/googletag.svg" width="32" height="32" alt="Google Tag (conversões)" title="Google Tag (conversões)">&nbsp;
      <img src="assets/integracoes/tiktok.png" width="32" height="32" alt="TikTok Ads" title="TikTok Ads">&nbsp;
      <img src="assets/integracoes/chatgpt.png" width="32" height="32" alt="ChatGPT Ads" title="ChatGPT Ads">&nbsp;
      <img src="assets/integracoes/cityads.png" width="32" height="32" alt="CityAds" title="CityAds">
    </td>
  </tr>
  <tr>
    <td><b>Arquivos</b></td>
    <td>
      <img src="assets/integracoes/googledrive.png" width="32" height="32" alt="Google Drive" title="Google Drive">
    </td>
  </tr>
</table>

<sub>Passe o mouse sobre um ícone para ver o nome.</sub>

### IA no desenvolvimento

Já passei por várias ferramentas de IA para programar: **Claude Code**, **Codex**, **Cursor**, **Kiro**, **Grok**, **DeepSeek** e outras.

A IA acelera a execução; as decisões e a validação ficam comigo.

### Formação

- 🎓 Bacharelado em Sistemas de Informação, Centro Universitário de Excelência (2025)
- 📚 MBA em Arquitetura de Software: Cloud, Dados e IA, Instituto Infnet (início em 2027)

---

<p align="center">
  <i>Aberto a conversas sobre oportunidades em desenvolvimento back-end e full stack.</i>
</p>
