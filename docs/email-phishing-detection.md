# Email Phishing Detection System - Arhitekturni Pregled

## Pregled Sistema

Ovaj dokument opisuje arhitekturu **Email Phishing Detection** sistema - integrisanog rešenja za detekciju i sprečavanje phishing napada na email sisteme.

## Arhitekturni Dijagram

```mermaid
graph TB
    A[Email Server] -->|Raw Emails| B[Email Gateway]
    B -->|Parse & Extract| C[Email Analyzer]
    
    C -->|Headers & Metadata| D[Header Analyzer]
    C -->|Content| E[Content Analyzer]
    C -->|URLs & Links| F[URL Analyzer]
    
    D -->|SPF/DKIM/DMARC| G[Authentication Check]
    E -->|Text & Attachments| H[ML Model]
    F -->|Domain Check| I[Reputation Database]
    
    G -->|Results| J[Risk Scorer]
    H -->|Predictions| J
    I -->|Reputation Score| J
    
    J -->|High Risk| K[Alert System]
    J -->|Medium Risk| L[Quarantine]
    J -->|Low Risk| M[Inbox]
    
    K -->|Notify Admin| N[Admin Dashboard]
    L -->|Review Queue| N
    M -->|Log| O[Analytics Engine]
    
    N -->|Manual Review| P{Decision}
    P -->|Approve| M
    P -->|Reject| Q[Spam Folder]
    
    O -->|Reports & Stats| R[Security Monitoring]
    
    style A fill:#e1f5ff
    style K fill:#ffcdd2
    style M fill:#c8e6c9
    style N fill:#fff9c4
    style R fill:#f3e5f5
```

## Komponente Sistema

### 1. **Email Gateway** 📬
- Ulazna tačka za sve dolazne emaile
- Prosljeđivanje poruka kroz pipeline za analizu
- Protokoli: SMTP, IMAP, POP3

### 2. **Email Analyzer** 🔍
- Parsing i ekstrakcija podataka iz emaila
- Razdvajanje na:
  - Headers (zaglavlje)
  - Content (sadržaj)
  - Attachments (prilozi)
  - URLs (linkovi)

### 3. **Header Analyzer** 📋
- Validacija SPF (Sender Policy Framework)
- Proveravanja DKIM (DomainKeys Identified Mail)
- Analiza DMARC (Domain-based Message Authentication)
- Detekcija spoofing-a

### 4. **Content Analyzer** 📝
- Analiza tekstualnog sadržaja
- Detekcija phishing teksta
- Machine Learning obrada
- Klasifikacija jezika i tona

### 5. **URL Analyzer** 🔗
- Ekstrakcija i analiza linkova
- Provera domena
- Detekcija malicioznih URL-ova
- Shortener razrešavanje

### 6. **Reputation Database** 💾
- Baza poznate maliciozne domine
- Blacklist/Whitelist
- Threat intelligence integracija
- Real-time ažuriranje

### 7. **ML Model** 🤖
- Machine Learning model za phishing detekciju
- Obučen na poznatim phishing emailima
- Kontinualno poboljšanje
- Feature engineering

### 8. **Risk Scorer** ⚖️
- Kombinovanje rezultata iz svih analiza
- Kalkulacija ukupnog rizika
- Skaliranje: Low, Medium, High
- Decision making

### 9. **Alert System** 🚨
- Slanje upozorenja za visoki rizik
- Email notifikacije
- Slack/Teams integracija
- Real-time alerts

### 10. **Quarantine** 🔒
- Privremeno čuvanje sumljivih emaila
- Srednji rizik - manuelna revizija
- Admin interface za pregled

### 11. **Admin Dashboard** 📊
- Web UI za upravljanje
- Manual review queue
- Approve/Reject odluke
- Analytics i izvještaji

### 12. **Analytics Engine** 📈
- Prikupljanje statistike
- Izvještavanje
- Trend analiza
- Performance monitoring

### 13. **Security Monitoring** 🛡️
- Centralizovano praćenje
- Logging i auditing
- Real-time alerte
- Compliance reporting

## Tok Podataka

```
1. Email Ulaz
   ↓
2. Parsing & Ekstrakcija
   ↓
3. Paralelna Analiza (Headers, Content, URLs)
   ↓
4. Risk Scoring
   ↓
5. Odluka (Quarantine/Inbox/Reject)
   ↓
6. Admin Review (ako je potrebna)
   ↓
7. Finalna Klasifikacija
   ↓
8. Logging & Analytics
```

## Karakteristike

✅ **Real-time Detekcija** - Instant analiza dolaznih emaila  
✅ **Multi-layer Protection** - Više nivoa sigurnosti  
✅ **ML-powered** - Machine Learning obrada  
✅ **Manual Review** - Admin kontrola kada je potrebna  
✅ **Reporting** - Detaljni izvještaji i analitika  
✅ **Integration Ready** - Lako se integruje sa email serverima  

## Tehnologije

- **Backend**: Python, Node.js
- **ML Framework**: TensorFlow, Scikit-learn
- **Database**: PostgreSQL, Redis
- **Message Queue**: RabbitMQ, Kafka
- **Frontend**: React, Vue.js
- **Monitoring**: ELK Stack, Prometheus
- **Deployment**: Docker, Kubernetes

## Bezbijednost

🔐 End-to-end enkriptacija  
🔐 Secure API komunikacija  
🔐 User authentication & authorization  
🔐 Audit logging  
🔐 GDPR compliant  

---

**Kreiran**: 2026-08-25  
**Verzija**: 1.0
