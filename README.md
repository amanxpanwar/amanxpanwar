<div align="center">

# Hi, I'm Aman Panwar 👋

<a href="https://aman-portfolio-indol.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3000&pause=800&color=8B5CF6&center=true&vCenter=true&width=620&lines=Backend+engineer+%C2%B7+Node.js+%C2%B7+MongoDB+%C2%B7+Redis;Pricing+engine+for+3+lakh%2B+product+variants;Listing+page%3A+4+s+%E2%86%92+86+ms;I+like+concurrency+bugs+and+payment+edge+cases" alt="Typing intro" />
</a>

<a href="https://aman-portfolio-indol.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/amanxpanwar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://x.com/ssh_aman"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
<a href="mailto:amanpanwar1672@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

### 🛠️ What I do

Software developer at **Bytive Technologies** with 1.5 years of production experience. I build the backend for **PC Jeweller**, a listed jewellery company:

- 💰 **Pricing engine:** prices 3 lakh+ product variants from the live gold rate
- 🏬 **Store sync:** keeps 51 retail stores in sync with the website over Azure Service Bus
- 💳 **Payments:** PayU and VoucherGram integration with hash verification and idempotent webhooks
- ⚡ **Performance:** cut the product listing page from **4 s to 86 ms** by changing how the data is stored

### 🚀 Projects

| Project | What it does |
|---|---|
| [**ticket-master**](https://github.com/amanxpanwar/ticket-master) | Ticket booking with microservices that sells each seat exactly once under heavy concurrency: Redis holds, a compare-and-swap UPDATE and a UNIQUE constraint as the last guard. Queue admission, outbox pattern, payment reconciliation. |
| [**url-shortner**](https://github.com/amanxpanwar/url-shortner) | URL shortener with Base62 codes, Redis cache-aside with stampede protection, and async click analytics on Redis Streams. |

**How ticket-master stops double-booking:**

```mermaid
flowchart LR
    U[50 buyers, 1 seat] --> G[Gateway<br/>rate limit]
    G --> L1[1. Redis hold<br/>atomic Lua + TTL]
    L1 --> L2[2. Conditional UPDATE<br/>WHERE status = 'available']
    L2 --> L3[3. UNIQUE constraint<br/>on seat + event]
    L3 --> OK[✅ 1 booking<br/>49 × 409]
```

System design write-ups for each project are on my [portfolio](https://aman-portfolio-indol.vercel.app/).

### 🧰 Tech

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,postgres,js,ts,react,nextjs,docker,azure,git,linux&perline=13" alt="Tech stack" />
</p>

### 📈 Right now

- Learning: distributed systems and system design in depth
- Open to: backend roles in Bangalore

