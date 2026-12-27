# Lead Form Auto-Responder by Service (n8n)

An n8n workflow that watches a Google Forms response sheet and sends each new lead a personalized email, depending on the marketing service they selected.

[![n8n workflow](https://github.com/KaryneMiranda/n8n_FluxoDeEmailComFormulario/blob/08f2a63d4d290430371f677db51aceb75a0a5887/Workflow_n8n%20-%20Hastag%20Formul%C3%A1rio.png)
## What it does

1. **Detects** every new row added to the Google Sheet that collects the form responses.
2. **Routes** the lead with a Switch node, based on the answer to *"What is your marketing focus right now?"*:
   - **Tráfego Pago** (Paid Traffic): sends a checklist (ad account access, monthly budget, top 3 products or services).
   - **Social Media**: asks for reference profiles, the current logo and access to the profiles to be managed.
   - **Consultoria Estratégica** (Strategic Consulting): asks three diagnostic questions before the first meeting (main sales challenge, 12-month goal, ideal customer).
3. **Sends** the matching email through Gmail, personalized with the lead's name and company.

## Workflow nodes

| Node | Type | Role |
|---|---|---|
| Google Sheets Trigger | Trigger | Fires when a new form response row is added (polls every minute) |
| Switch | Router | Chooses the path by the "marketing focus" answer |
| Send a message | Gmail | Email for Paid Traffic leads |
| Send a message1 | Gmail | Email for Social Media leads |
| Send a message2 | Gmail | Email for Strategic Consulting leads |

## Requirements

- [n8n](https://n8n.io) (self-hosted or cloud)
- A Google account with Google Forms, Google Sheets and Gmail (OAuth2)

## Setup

1. **Create the form** in Google Forms and link it to a Google Sheet. Use these questions (the names must match, because the workflow reads them as column headers):
   - `Nome Completo`
   - `Nome da Empresa`
   - `E-mail de Contato Principal`
   - `Qual o seu foco em marketing nesse momento que podemos ajudar?` (multiple choice with exactly: `Tráfego Pago`, `Social Media`, `Consultoria Estratégica`)

   A header-only example is in [`sheets/form_responses_template.csv`](sheets/form_responses_template.csv).

2. **Import the workflow**: in n8n, go to *Workflows → Import from File* and choose `workflow.json`.

3. **Create the credentials** in n8n and select them in the nodes:
   - Google Sheets Trigger OAuth2 (Google Sheets Trigger)
   - Gmail OAuth2 (the three Send a message nodes)

4. **Select your response sheet** in the Google Sheets Trigger node.

5. **Edit the email texts** in the three Gmail nodes with your own company name and wording.

6. **Test with a form submission**, then activate the workflow.

## Notes

- The Switch uses an exact, case-sensitive match. If the form options change, update the rules too.
- Credentials are **not** included in the exported JSON. Each user must create their own.
- The Social Media email contains the expression `{{ $execution.resumeUrl }}`, which only works with a Wait node. Replace it with a real link (for example, a sample content calendar) or remove that line.
- Company name and email texts are examples. Replace them before using the workflow with real leads.

## Ideas for improvement

- Save each lead and the email sent in a CRM sheet.
- Add a default Switch output for answers that match no rule.
- Notify the sales team on Slack or WhatsApp for every new lead.
- Add a follow-up email after a few days if there is no reply.

## Tech stack

n8n · Google Sheets API · Gmail API
