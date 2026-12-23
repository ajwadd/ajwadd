<div align="center">

<img src="./assets/header.svg" width="100%" alt="Abdelhafid Belfqir — Full-Stack Software Engineer" />

<br/>

<a href="mailto:hafid.belfqir@gmail.com">
  <img src="https://img.shields.io/badge/Contact_Me-hafid.belfqir%40gmail.com-6366F1?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://github.com/ajwadd?tab=repositories">
  <img src="https://img.shields.io/badge/Projects-21%2B_Repositories-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
</a>
<a href="https://github.com/ajwadd/eventpro-api">
  <img src="https://img.shields.io/badge/Flagship-EventPro_Cloud_AWS-F59E0B?style=for-the-badge&logo=amazonaws&logoColor=white" alt="EventPro AWS" />
</a>

</div>

<br/>

## 🎯 Profil Ingénieur

> Je conçois et déploie des applications **Full-Stack orientées production**, avec une forte expertise en **Java / Spring Boot**, **Angular / React**, **Sécurité applicative (JWT, RBAC, OAuth2/Keycloak)** et **Cloud AWS**.

<table>
  <tr>
    <td align="center" width="25%">
      <strong>⚙️ Backend</strong><br/>
      <sub>Java 17 • Spring Boot 3<br/>Microservices • JPA / SQL<br/>Concurrency & Idempotency</sub>
    </td>
    <td align="center" width="25%">
      <strong>🔐 Sécurité & IAM</strong><br/>
      <sub>Spring Security • JWT<br/>RBAC • Anti-IDOR<br/>Keycloak OIDC / OAuth2</sub>
    </td>
    <td align="center" width="25%">
      <strong>🎨 Frontend & Mobile</strong><br/>
      <sub>Angular (Standalone)<br/>React • Redux • TypeScript<br/>Ionic / Capacitor</sub>
    </td>
    <td align="center" width="25%">
      <strong>☁️ Cloud & DevOps</strong><br/>
      <sub>AWS EC2 • RDS • VPC<br/>Security Groups • SSL<br/>Docker • Linux • systemd</sub>
    </td>
  </tr>
</table>

---

## ⭐ Projet Phare — EventPro (Billetterie Full-Stack déployée sur AWS)

Plateforme complète de gestion d'événements et billetterie haute concurrence :
- **Backend ([`eventpro-api`](https://github.com/ajwadd/eventpro-api))** : verrous pessimistes (`PESSIMISTIC_WRITE`), réservations temporaires 10 min + scheduler, paiements idempotents, compostage unique (`409 Conflict`), règle de remboursement 48h, sécurité **JWT + RBAC** (`CLIENT`, `ORGANISATEUR`, `AGENT`, `ADMIN`), tests unitaires JUnit 5 / Mockito.
- **Frontend ([`eventpro-frontend`](https://github.com/ajwadd/eventpro-frontend))** : Angular Standalone + Signals, intercepteur JWT Bearer, Role Guards, catalogue, checkout avec compte à rebours 10 min, e-billets, scanner Check-In et dashboard Organisateur.
- **Infrastructure AWS** : Déployé sur **Amazon EC2** (`Amazon Linux 2023`, `systemd`) + **Amazon RDS PostgreSQL privé** (SSL obligatoire, chiffrement au repos, Security Groups dédiés, secrets externalisés).

```mermaid
flowchart LR
    UI["Angular Frontend\n(Standalone • Signals • JWT)"] -->|"REST API + Bearer JWT"| API["EventPro API (Spring Boot 3)\nAWS EC2 • systemd • RBAC"]
    API -->|"TCP 5432 + SSL\nPrivate VPC SG"| DB[("Amazon RDS PostgreSQL\nEncrypted • Non-Public")]
```

<div align="center">
  <a href="https://github.com/ajwadd/eventpro-api">
    <img src="https://img.shields.io/badge/Explore_Backend-eventpro--api-6366F1?style=for-the-badge&logo=springboot&logoColor=white" />
  </a>
  <a href="https://github.com/ajwadd/eventpro-frontend">
    <img src="https://img.shields.io/badge/Explore_Frontend-eventpro--frontend-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
  </a>
</div>

---

## 💼 Autres Projets Réalisés

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏦 <a href="https://github.com/ajwadd/Microservices-EBank">Microservices-EBank</a></h3>
      <p>Architecture bancaire distribuée en <strong>Microservices</strong> (Java / Spring Boot), découpage par domaines métier et communication inter-services.</p>
      <p>
        <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/Microservices-0F172A?style=flat-square" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>👥 <a href="https://github.com/ajwadd/Smart-SIRH">Smart-SIRH</a></h3>
      <p>Système d'Information Ressources Humaines (SIRH) conçu en Java / Spring Boot pour automatiser et centraliser la gestion RH.</p>
      <p>
        <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛒 <a href="https://github.com/ajwadd/react-ecommerce-frontend">E-Commerce Full-Stack (MERN)</a></h3>
      <p>Boutique e-commerce complète avec <a href="https://github.com/ajwadd/react-ecommerce-frontend">React / Redux</a> côté client et <a href="https://github.com/ajwadd/ExpressJs-Ecommerce-backend">Node.js / Express</a> côté API.</p>
      <p>
        <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
        <img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" />
        <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>📱 <a href="https://github.com/ajwadd/ionic-booking-mobile-app">Ionic Booking Mobile</a> & <a href="https://github.com/ajwadd/Admin-dashboard-material-ui">Admin UI</a></h3>
      <p>Application mobile cross-platform de réservation (Ionic / Capacitor / TypeScript) et tableau de bord d'administration moderne Material UI.</p>
      <p>
        <img src="https://img.shields.io/badge/Ionic-3880FF?style=flat-square&logo=ionic&logoColor=white" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/Material_UI-007FFF?style=flat-square&logo=mui&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

## 🛠️ Stack Technique

<div align="center">

| Domaine | Technologies |
| :--- | :--- |
| **Backend** | <img src="https://skillicons.dev/icons?i=java,spring,nodejs,express,maven" height="34" /> |
| **Frontend & Mobile** | <img src="https://skillicons.dev/icons?i=angular,ts,react,redux,js,html,css,materialui" height="34" /> |
| **Cloud, BDD & DevOps** | <img src="https://skillicons.dev/icons?i=aws,docker,postgres,mysql,linux,git,github,postman" height="34" /> |

<br/>

<img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
<img src="https://img.shields.io/badge/Keycloak_IAM-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" />
<img src="https://img.shields.io/badge/OAuth_2.0_%2F_OIDC-EB5424?style=flat-square" />
<img src="https://img.shields.io/badge/JUnit_5_%26_Mockito-25A162?style=flat-square&logo=junit5&logoColor=white" />
<img src="https://img.shields.io/badge/AWS_EC2_%26_RDS-FF9900?style=flat-square&logo=amazonaws&logoColor=white" />

</div>

---

## 📊 Activité & Statistiques GitHub

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=ajwadd&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b1120&title_color=818cf8&icon_color=38bdf8&text_color=e2e8f0" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ajwadd&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b1120&title_color=818cf8&text_color=e2e8f0" alt="Top Languages" />
</div>

<br/>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=ajwadd&theme=tokyonight&hide_border=true&background=0b1120&ring=6366f1&fire=f59e0b&currStreakLabel=38bdf8" alt="GitHub Streak" />
</div>

<br/>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ajwadd&bg_color=0b1120&color=e2e8f0&line=6366f1&point=38bdf8&area=true&area_color=6366f1&hide_border=true" width="100%" alt="Activity Graph" />
</div>

<br/>

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="Footer" />
</div>
