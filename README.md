# Filipe Andrade Martins

**Software Engineer | AWS | Agentic Systems | FDE | Blockchain & Web3**

Software Engineer building **serverless applications and AI agents on AWS**, with hands-on projects in **agentic payments using the x402 protocol** and **synthetic dataset creation for AI training**.

My current focus is on **agents that can pay for the data they need**, with spending limits, wallet custody, and access control enforced outside the model.

### Currently at

<table>
  <tr>
    <td align="center"><a href="https://compass.uol"><img src="logo-air-compass-uol.png" width="90" alt="AI/R Compass UOL"></a><br><b>AI/R Compass UOL</b></td>
    <td align="center"><img src="logo-ceia.png" width="90" alt="CEIA"><br><b>CEIA</b></td>
    <td align="center"><a href="https://www.ifg.edu.br"><img src="logo-ifg.png" width="90" alt="Instituto Federal de Goiás"></a><br><b>IFG</b></td>
  </tr>
</table>

### Areas of Expertise

- **AI & Agentic Systems** — AI agents with Strands, Amazon Bedrock, AgentCore Runtime, and tool use
- **Cloud & Serverless** — APIs on AWS Lambda and API Gateway, authentication with Cognito, and infrastructure as code with CDK
- **Synthetic Data** — simulation-based dataset creation with RuFaS, pairwise scenario design, and automated Python pipelines
- **Blockchain & Web3** — x402 payments, USDC on Base Sepolia (testnet), EIP-3009 signatures, and wallet keys held in AWS KMS
- **Distributed Systems** — messaging with RabbitMQ, producer/consumer workflows, and TCP socket communication

### Core Stack

**AWS:** Lambda · API Gateway · DynamoDB · Cognito · KMS · Bedrock · AgentCore · CDK

**Engineering:** TypeScript · Node.js · Python · Java · Docker · RabbitMQ · GitHub Actions

**Web3:** x402 · EIP-3009 · USDC · Base Sepolia

### Featured Projects

**[agentic-payments-x402](https://github.com/FilipeAndrade404/agentic-payments-x402)** — a shopping agent on AWS that pays for coupon and shipping data only when it can change the answer, always within a budget the model cannot alter.

- Picked the cheapest store in **20 of 20** simulated carts
- Reduced the average final order cost by **4.3%** compared with choosing by list price
- Signs payments with a key that never leaves AWS KMS

**[RuFaS-pairwise-dataset](https://github.com/FilipeAndrade404/RuFaS-pairwise-dataset)** — a synthetic dataset pipeline for a project I take part in, using the RuFaS dairy farm simulator to produce daily, per-cow milk data intended for training a foundation model.

- Designed around **154 simulation scenarios** covering all **834 factor pairs**, varying herd size, period, location, and milking frequency, among others
- Automates the whole flow: matrix verification, input generation, parallel and resumable runs, and dataset consolidation
- Extends RuFaS to report methane emissions and feed intake in each cow's daily record

---

Exploring how **cloud, AI agents, and programmable payments can work together in secure and practical applications.**
