# Care to Share

A Django app that helps patients prepare for doctor visits: track appointments, record symptoms and questions, print a pre-visit summary, use the visit companion, and follow post-visit instructions. A local sentence-embedding model recommends educational articles for each health concern.

**Parts 4 & 5 (evaluation, deployment, cost, security):** see [EVALUATION_AND_DEPLOYMENT.md](EVALUATION_AND_DEPLOYMENT.md).

## Local setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
echo "SECRET_KEY=$(python -c 'import secrets; print(secrets.token_urlsafe(50))')" > .env
python manage.py migrate
python manage.py seed_demo        # 30 articles + embeddings + a demo user
python manage.py runserver
```

Open http://localhost:8000. The demo user is `demo`; the password is in `ai_services/management/commands/seed_demo.py`. The first run downloads the `all-MiniLM-L6-v2` model (~90 MB). The AI summary's "Improve Wording" button also needs [Ollama](https://ollama.com) running with `ollama pull qwen2.5:0.5b`; without it, that button shows an error and everything else works.

## Production-mode deployment (local)

```bash
./deploy_local.sh        # gunicorn, DEBUG=False, model pre-loaded → http://localhost:8000
```

This installs the dependencies, generates a secret key (stored in git-ignored `.env.local`), migrates, seeds the article library and the demo user, then serves the app. See section 5.1 of [EVALUATION_AND_DEPLOYMENT.md](EVALUATION_AND_DEPLOYMENT.md) for why the deployment is local, and for the Render Blueprint (`render.yaml`) that deploys the same app to the cloud.

## Commands

| Command | Purpose |
|---|---|
| `python manage.py seed_resources [--embed]` | Load or refresh the article library |
| `python manage.py evaluate_recommender --strategy {baseline,improved} [--cases FILE] [--save]` | Run the labelled evaluation set |
| `python manage.py test` | Run the tests |
| `gunicorn config.wsgi:application -c gunicorn.conf.py` | Production server |

# Care to Share
### A Patient-Centered Healthcare Appointment Companion

Care to Share is a Django-based web application designed to improve communication and organization throughout healthcare appointments. Patients often struggle to remember questions they intended to ask, understand unfamiliar medical terminology, or keep track of follow-up instructions after leaving an appointment.

Care to Share addresses these challenges by providing a centralized platform that supports patients **before, during, and after medical appointments**. The application combines structured health information management with AI-assisted tools to help patients prepare for conversations with healthcare providers, record important information, and better understand their next steps.

## Key Features

### 1. Before Your Visit — Appointment Preparation

Patients can prepare for upcoming appointments by recording and organizing their health concerns.

- Create, edit, and delete appointments.
- Record symptoms, descriptions, severity levels, and priorities.
- Document symptom onset, frequency, duration, triggers, and relieving factors.
- Prepare questions to discuss with a healthcare provider.
- Generate a structured pre-visit summary using patient-entered information.
- Use AI-assisted wording suggestions to improve clarity.
- Review and edit summaries before saving.
- Print or export an appointment preparation sheet as a PDF.

### 2. During Your Visit — Visit Companion

The Visit Companion helps patients document information during their appointments.

- Access previously prepared questions.
- Record healthcare providers' responses.
- Mark questions as discussed.
- Track progress through prepared concerns.
- Save responses for later reference.

### 3. After Your Visit — Follow-Up Management

Patients can organize and review instructions after an appointment.

- Record physician instructions and follow-up recommendations.
- Categorize instructions by type.
- Assign due dates to individual tasks.
- Track completed and incomplete instructions.
- Enter multiple instructions separated by semicolons, creating individually tracked tasks.
- Generate AI-assisted plain-language explanations.
- Compare original instructions with AI-generated wording.
- Review and edit explanations before saving.
- Create a printable post-visit summary containing recorded responses, instructions, explanations, and follow-up tasks.

### 4. Additional Features

- User registration, login, and logout.
- User-specific appointment management.
- Symptom history across appointments.
- Educational resources associated with health concerns.
- Organized dashboard and appointment detail pages.
- Responsive interface for viewing appointment information.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Django 5.2 |
| Frontend | HTML, CSS, JavaScript, Django Templates |
| Database | SQLite for local development |
| AI Integration | Ollama |
| AI Model | Qwen2.5 0.5B (`qwen2.5:0.5b`) |
| Dependency Management | pip, `requirements.txt` |
| Version Control | Git and GitHub |

## System Overview

Care to Share uses Django's Model-View-Template architecture.

**Models:** Store appointments, health concerns, physician responses, and visit instructions.

**Views:** Handle user authentication, form submissions, data retrieval, appointment management, and AI integration.

**Templates:** Present appointment information, preparation summaries, Visit Companion, post-visit instructions, and AI review interfaces.

**AI Services:** Communicate with a locally running Ollama model to generate optional plain-language wording suggestions.

AI-generated content is presented separately from the original patient-entered or physician-provided information.

## Installation and Setup

### Prerequisites

Before running the application, install:

- Python 3.12 or a compatible version
- Git
- pip
- Ollama for local AI functionality

### 1. Clone the Repository

```bash
git clone https://github.com/jacquelineshin/Care-to-Share.git
cd Care-to-Share
```

### 2. Create a Virtual Environment

For macOS or Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

For Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

This installs the Python packages required by the Django application, including Django, Ollama's Python client, and applicable environment and deployment packages.

### 4. Configure Environment Variables

Create a `.env` file in the project root directory (the same directory as `manage.py`).

If an `.env.example` file is provided, use it as the starting point:

```bash
cp .env.example .env
```

For local development, the configuration may include:

```dotenv
SECRET_KEY=replace-with-a-unique-secret-key
DJANGO_HTTPS=False
```

Generate a unique Django secret key rather than using the example value. Other environment variables must be configured according to `config/settings.py` and `.env.example`.

Do not commit the `.env` file or any real credentials to GitHub.

### 5. Initialize the Database

Apply the existing Django migrations:

```bash
python manage.py migrate
```

This creates the necessary database tables for the application's models.

### 6. Set Up Ollama

Care to Share uses Ollama to run a local language model.

Download and install Ollama from:

https://ollama.com

Then download the model:

```bash
ollama pull qwen2.5:0.5b
```

Ensure the Ollama service is running before using the AI features. Depending on the operating system and installation method, this may involve opening the Ollama application or running:

```bash
ollama serve
```

The application's AI features communicate with the local Ollama service. An external OpenAI API key is not required for the Ollama-based workflows.

### 7. Run the Django Application

Check the Django configuration:

```bash
python manage.py check
```

Start the development server:

```bash
python manage.py runserver
```

Open the application in your browser:

http://127.0.0.1:8000/

Register a user account or log in to begin managing appointments.

## How to Use Care to Share

### Before an Appointment

1. Log in and create a new appointment.
2. Enter the healthcare provider, appointment date, and reason for the visit.
3. Add health concerns, symptom information, and questions.
4. Open the Pre-Visit Summary.
5. Generate and review the appointment preparation summary.
6. Save the reviewed summary or print the preparation sheet.

### During an Appointment

1. Open the appointment's Visit Companion.
2. Review prepared questions.
3. Record the provider's responses.
4. Mark questions as discussed.
5. Save the recorded information.

### After an Appointment

1. Add the healthcare provider's instructions.
2. Assign categories and due dates.
3. Track individual tasks as completed or incomplete.
4. Select **Explain in Simple Language** for an AI-assisted explanation.
5. Compare the AI-generated suggestion with the original instruction.
6. Edit and save the reviewed explanation.
7. Open the Post-Visit Summary to review or print a take-home document.

For demonstrations and testing, use fictional patient information.

## AI Integration

Care to Share incorporates local language model functionality using Ollama and Qwen2.5 0.5B.

### Pre-Visit AI Assistance

The application first creates a structured summary from the patient's entered information. An optional AI feature suggests clearer wording.

The review interface allows patients to compare and edit the generated text before saving their final summary.

### Post-Visit Plain-Language Explanations

Patients can request simplified explanations of instructions recorded after their appointments.

The application:

1. Retrieves the original instruction.
2. Sends the instruction to the locally running Ollama model.
3. Displays an AI-generated explanation for review.
4. Allows the patient to edit the explanation.
5. Saves the reviewed explanation separately from the original instruction.

The original instruction is preserved throughout this process.

### AI Safety Considerations

AI-generated explanations are not independently medically verified and may contain inaccurate or unsupported information.

Care to Share therefore:

- Preserves original patient-entered and physician-provided information.
- Separates AI suggestions from original instructions.
- Provides review and editing before saving AI-generated explanations.
- Encourages users to confirm unclear medical instructions with healthcare professionals.

Care to Share is an educational prototype and is not a substitute for professional medical advice or an official electronic health record.

## Evaluation and Testing

The application can be evaluated through functional testing of appointment management, AI integration, and the complete patient workflow.

Key areas include:

- Successful creation and retrieval of user-specific appointments.
- Accurate storage and display of patient concerns.
- Persistence of recorded physician responses.
- Correct separation and completion tracking of follow-up instructions.
- Successful generation and review of AI-assisted text.
- Preservation of original information during AI processing.
- Successful display and printing of appointment summaries.

Initial AI evaluation during development included summary-generation performance and question-retention testing. In a development test, generation completed in under five seconds and 7 of 8 patient questions were retained after a prompt revision. These are limited development observations, not clinical validation or a guarantee of performance.

## Current Limitations

Although the core application is functional, several limitations remain:

- The AI model may introduce inaccurate or unsupported information.
- The small local language model has limited medical reasoning capabilities.
- AI output quality depends on the clarity and completeness of the input.
- The application has not undergone clinical validation.
- Real patient use would require additional security, privacy, regulatory, and usability evaluation.
- AI functionality requires a running local Ollama service.
- Additional testing is needed across a broader range of medical instructions and user scenarios.

## Future Improvements

Potential next steps include:

- More comprehensive AI accuracy and safety evaluation.
- Enhanced follow-up reminders and notifications.
- Improved symptom tracking and visualization.
- Additional accessibility and multilingual support.
- More extensive usability testing with representative users.
- Production-grade deployment, privacy, and security improvements.

## Repository Structure

Important project components include:

```text
Care-to-Share/
├── appointments/
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── ai_services.py
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

This is an overview of the main application files; other configuration, deployment, and testing files may also be present.

## Project Purpose

Care to Share was developed as a Project 2 web application for INFO 490 Advanced AI Web App Studio at the University of Illinois Urbana-Champaign.

The project demonstrates Django web development, relational data modeling, user authentication, structured workflows, and local AI integration in a patient-centered application.

**Care to Share aims to help patients arrive prepared, communicate confidently, and leave with a clearer understanding of their care.**