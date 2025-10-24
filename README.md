# RAS RN — Monitoramento & Remanejamento

## Como rodar
1) Crie o banco e aplique os scripts:
```bash
createdb ras_rn
psql -d ras_rn -f db/schema.sql
psql -d ras_rn -f db/views.sql
psql -d ras_rn -f db/seeds.sql
```

2) Suba o servidor:
```bash
cd server
cp .env.example .env   # ajuste PGHOST/PGUSER/PGPASSWORD
npm install
npm start
```

3) Acesse `http://localhost:3000` e faça login com o token do usuário admin definido nos seeds: `devtoken-admin-123`.

4) Importadores (opcional para dados completos):
```bash
# a partir da raiz do projeto
node tools/import_municipios_rn.js ./tools/templates/municipios_rn.csv
node tools/import_sigtap.js ./tools/templates/sigtap_class.csv ./tools/templates/sigtap_proc_rede.csv
```
