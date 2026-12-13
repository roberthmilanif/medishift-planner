# MediShift Planner

**Passômetro de UTI com calculadoras de terapia intensiva.**

🇺🇸 [Read in English](README.md)

O MediShift Planner transforma cada paciente da UTI num cartão estruturado de passagem de plantão, para que a equipe que chega tenha o retrato da unidade inteira em poucos minutos. Foi criado por um médico intensivista no Brasil para uso diário nos plantões de UTI.

## Funcionalidades

- **Cartões de passagem** ordenados por prioridade (alta, média, baixa), com leito, prioridade e autor da última atualização.
- **DIH automático**: dias de internação calculados a partir da data de admissão.
- **Contagem de dias de antibiótico**: cada medicamento mostra o dia de tratamento (ex.: Meropenem D7) a partir da data de início.
- **Busca** por nome, leito, diagnóstico, condição atual, pendências e próximos passos.
- **Filtros** por prioridade e por autor.
- **Quadro compartilhado**: a equipe inteira lê e grava a mesma lista por meio de um backend; o botão de atualizar traz as últimas mudanças.
- **Calculadoras de UTI**: SOFA, clearance de creatinina (Cockcroft-Gault), Escala de Coma de Glasgow e RASS.
- **Layout responsivo** para celular, tablet e computador.
- **Sem etapa de build**: HTML, CSS e JavaScript puros.

## Como rodar

```bash
git clone https://github.com/roberthmilanif/medishift-planner.git
cd medishift-planner
python3 -m http.server 8000
# abra http://localhost:8000
```

As calculadoras funcionam sem backend. O quadro de pacientes precisa de um (veja abaixo).

## Backend

O frontend conversa com um web app do Google Apps Script, que guarda os dados no Google Planilhas. Antes de usar o quadro com pacientes reais, aponte a constante `API_URL`, no topo de `medishift-planner.js`, para a sua própria implantação.

| Requisição | Query / corpo | Resposta |
|---|---|---|
| `GET` | `?action=getPatients` | `{ "success": true, "patients": [ ... ] }` |
| `POST` | `{ "action": "savePatient", "patient": { ... } }` | `{ "success": true }` |
| `POST` | `{ "action": "deletePatient", "id": "..." }` | `{ "success": true }` |

Objeto do paciente:

```json
{
  "id": "string",
  "name": "string",
  "bedNumber": "string",
  "admissionDate": "AAAA-MM-DD",
  "priority": "Alta | Média | Baixa",
  "diagnosis": "string",
  "antibiotics": [{ "name": "string", "startDate": "AAAA-MM-DD" }],
  "currentCondition": "string",
  "pendingActions": "string",
  "nextSteps": "string",
  "author": "string",
  "lastModified": "data e hora ISO 8601"
}
```

## Publicação

É um site estático e roda em qualquer hospedagem estática. O repositório já traz workflows para GitHub Pages e Azure Static Web Apps em `.github/workflows`.

## Privacidade

A ferramenta lida com dados de pacientes. Prefira número do leito ou iniciais a nomes completos, e garanta que o acesso ao seu backend e a forma como ele guarda os dados sigam a LGPD e as normas da sua instituição.

## Uso clínico

O MediShift Planner apoia o trabalho clínico, mas não é um dispositivo médico. Confira sempre o resultado das calculadoras com o quadro clínico.

## Contribuições

Issues e pull requests são bem-vindos.

## Licença

[MIT](LICENSE) © 2026 Roberth Milani Fernandes Silva

Mantido por Dr. Roberth Milani ([@roberthmilanif](https://github.com/roberthmilanif)), médico intensivista.
