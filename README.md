# Déploiement local du portfolio — Aurélien Tonnerre

## Construction
```bash
docker build -t portfolio-aurelien-tonnerre:1.0 .
```

## Lancement
```bash
docker run --rm -d --name portfolio-test -p 8102:80 portfolio-aurelien-tonnerre:1.0
```

## Test
http://localhost:8102
