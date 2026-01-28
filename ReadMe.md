# AI Translation API


## Pull the Docker Images

Run the following commands in the terminal:  

```bash
docker pull ameurelmoukh/fastapi_translation_v2:latest
```

---

## 4️⃣ start the containers

Run the following commands:  

```bash
docker-compose up -d
```

## Endpoint
    POST `/translate`

    ## Input JSON
    ```json
    {
  "aboutUs": "We are a leading technology company specializing in artificial intelligence and machine learning solutions. Our team is dedicated to developing innovative products that sustainably transform businesses.",
  "jobTitle": "Senior Software Engineer",
  "tasks": [
    "Develop and maintain scalable web applications",
    "Collaborate with cross-functional teams to design and implement new features",
    "Write clean, efficient, and well-documented code",
    "Participate in code reviews and technical discussions",
    "Debug and resolve application issues"
  ],
  "offers": [
    "Competitive salary and performance-based bonuses",
    "Flexible working hours and remote work opportunities",
    "Health and dental insurance",
    "Opportunities for professional and personal development",
    "Stock options and equity programs",
    "Modern office with free snacks and beverages"
  ]
}


# Output Json

    {
    "translation": {
        "aboutUs": "Nous sommes une entreprise technologique de premier plan spécialisée dans les solutions d'intelligence artificielle et d'apprentissage automatique. Notre équipe est dédiée au développement de produits innovants qui transforment durablement les entreprises.",
        "jobTitle": "Ingénieur Logiciel Senior",
        "tasks": [
            "Développer et maintenir des applications web évolutives",
            "Collaborer avec des équipes transversales pour concevoir et mettre en œuvre de nouvelles fonctionnalités",
            "Rédiger un code propre, efficace et bien documenté",
            "Participer à des revues de code et à des discussions techniques",
            "Déboguer et résoudre les problèmes d'application"
        ],
        "offers": [
            "Un salaire compétitif et des primes basées sur la performance",
            "Horaires de travail flexibles et des possibilités de télétravail",
            "Assurance maladie et dentaire",
            "Opportunités de développement professionnel et personnel",
            "Options d'achat d'actions et programmes d'actions en participation",
            "Bureau moderne avec des collations et boissons gratuites"
        ]
    },
    "detected_source_lang": "en",
    "target_lang": "fr"
}