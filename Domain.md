# Multi-Tenant Domain

# DOMAINS
```
CREATE SCHEMA core;
CREATE SCHEMA identity;
CREATE SCHEMA academic;
CREATE SCHEMA learning;
CREATE SCHEMA evaluation;
CREATE SCHEMA enrollment;
CREATE SCHEMA ai;
CREATE SCHEMA billing;
CREATE SCHEMA analytics;
CREATE SCHEMA security;
```


```
CREATE TABLE core.tenants (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    domain VARCHAR(255) UNIQUE,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP NOT NULL
);

CREATE TABLE core.tenant_settings (
    tenant_id UUID PRIMARY KEY,
    timezone VARCHAR(50),
    locale VARCHAR(20),
    ai_enabled BOOLEAN DEFAULT TRUE,

   CONSTRAINT fk_settings_tenant
    FOREIGN KEY (tenant_id)
    REFERENCES tenants(id)
);

CREATE TABLE core.tenant_domains (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    domain VARCHAR(255) UNIQUE,

    CONSTRAINT fk_domain_tenant
    FOREIGN KEY (tenant_id)
    REFERENCES tenants(id)
);

```

# USERS DOMAIN
### identity

```
CREATE TABLE identity.users (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    email VARCHAR(255) NOT NULL,
    password_hash TEXT,
    status VARCHAR(20),
    created_at TIMESTAMP,

    CONSTRAINT uq_user_email UNIQUE(email),

    CONSTRAINT fk_user_tenant
    FOREIGN KEY (tenant_id)
    REFERENCES core.tenants(id)
);
```

### profiles
```
CREATE TABLE identity.profiles (
    user_id UUID PRIMARY KEY,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    avatar_url TEXT,

    CONSTRAINT fk_profile_user
    FOREIGN KEY (user_id)
    REFERENCES identity.users(id)
);
```

### roles
```
CREATE TABLE identity.roles (
    id UUID PRIMARY KEY,
    name VARCHAR(50) UNIQUE
);
```

### user_roles
```
CREATE TABLE identity.user_roles (
    user_id UUID,
    role_id UUID,

    PRIMARY KEY (user_id, role_id),

    FOREIGN KEY (user_id) REFERENCES identity.users(id),
    FOREIGN KEY (role_id) REFERENCES identity.roles(id)
);

```

### permissions
```
CREATE TABLE identity.permissions (
    id UUID PRIMARY KEY,
    name VARCHAR(100) UNIQUE
);
```

### role_permissions
```
CREATE TABLE identity.role_permissions (
    role_id UUID,
    permission_id UUID,

    PRIMARY KEY(role_id, permission_id),

    FOREIGN KEY(role_id) REFERENCES identity.roles(id),
    FOREIGN KEY(permission_id) REFERENCES identity.permissions(id)
);
```

# ACADEMIC DOMAIN

### programs
```
CREATE TABLE academic.programs (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    name VARCHAR(255),
    degree_type VARCHAR(50),
    duration_semesters INT,

    FOREIGN KEY (tenant_id)
    REFERENCES core.tenants(id)
);
```

### curriculums
```
CREATE TABLE academic.curriculums (
    id UUID PRIMARY KEY,
    program_id UUID,
    version INT,
    created_at TIMESTAMP,

    FOREIGN KEY(program_id)
    REFERENCES academic.programs(id)
);
```

### semesters
```
CREATE TABLE academic.semesters (
    id UUID PRIMARY KEY,
    curriculum_id UUID,
    semester_number INT,

    FOREIGN KEY(curriculum_id)
    REFERENCES academic.curriculums(id)
);
```

### courses
```
CREATE TABLE academic.courses (
    id UUID PRIMARY KEY,
    tenant_id UUID,
    title VARCHAR(255),
    description TEXT,
    credits INT,

    CONSTRAINT chk_credits
    CHECK (credits BETWEEN 1 AND 30),

    FOREIGN KEY (tenant_id)
    REFERENCES core.tenants(id)
);
```

### course_prerequisites
```
CREATE TABLE academic.course_prerequisites (
    course_id UUID,
    prerequisite_course_id UUID,

    PRIMARY KEY(course_id, prerequisite_course_id),

    FOREIGN KEY(course_id) REFERENCES academic.courses(id),
    FOREIGN KEY(prerequisite_course_id) REFERENCES academic.courses(id)
);
```

### semester_courses
```
CREATE TABLE academic.semester_courses (
    semester_id UUID,
    course_id UUID,

    PRIMARY KEY(semester_id, course_id),

    FOREIGN KEY(semester_id) REFERENCES academic.semesters(id),
    FOREIGN KEY(course_id) REFERENCES academic.courses(id)
);
```

# LEARNING DOMAIN (LMS)

### modules
```
CREATE TABLE learning.modules (
    id UUID PRIMARY KEY,
    course_id UUID,
    title VARCHAR(255),
    order_index INT,

    FOREIGN KEY(course_id)
    REFERENCES academic.courses(id)
);
```

### lessons
```
CREATE TABLE learning.lessons (
    id UUID PRIMARY KEY,
    module_id UUID,
    title VARCHAR(255),
    content TEXT,

    FOREIGN KEY(module_id)
    REFERENCES learning.modules(id)
);
```

### lesson_resources
```
CREATE TABLE learning.lesson_resources (
    id UUID PRIMARY KEY,
    lesson_id UUID,
    resource_type VARCHAR(50),
    url TEXT,

    FOREIGN KEY(lesson_id)
    REFERENCES learning.lessons(id)
);
```

##### Types:

* VIDEO
* PDF
* ARTICLE
* LINK

### lesson_progress
```
CREATE TABLE learning.lesson_progress (
    student_id UUID,
    lesson_id UUID,
    completed BOOLEAN,

    PRIMARY KEY(student_id, lesson_id),

    FOREIGN KEY(lesson_id)
    REFERENCES learning.lessons(id)
);
```

# ENROLLMENT DOMAIN

### enrollments
```
CREATE TABLE enrollment.enrollments (

    id UUID PRIMARY KEY,

    tenant_id UUID NOT NULL,
    student_id UUID NOT NULL,
    program_id UUID NOT NULL,

    enrollment_date TIMESTAMP NOT NULL,

    status VARCHAR(20) NOT NULL,

    CONSTRAINT fk_enrollment_program
    FOREIGN KEY (program_id)
    REFERENCES academic.programs(id),

    CONSTRAINT chk_enrollment_status
    CHECK (status IN ('ACTIVE','SUSPENDED','GRADUATED','CANCELLED'))
);
```

### program_cohorts
```
CREATE TABLE enrollment.program_cohorts (

    id UUID PRIMARY KEY,

    program_id UUID NOT NULL,

    name VARCHAR(100),

    start_date DATE,
    end_date DATE,

    FOREIGN KEY (program_id)
    REFERENCES academic.programs(id)
);
```

### student_cohorts
```
CREATE TABLE enrollment.student_cohorts (

    student_id UUID,
    cohort_id UUID,

    PRIMARY KEY(student_id, cohort_id),

    FOREIGN KEY(cohort_id)
    REFERENCES enrollment.program_cohorts(id)
);
```

### student_courses
```
CREATE TABLE enrollment.student_courses (

    id UUID PRIMARY KEY,

    student_id UUID NOT NULL,
    course_id UUID NOT NULL,

    status VARCHAR(20),

    enrolled_at TIMESTAMP,

    CONSTRAINT fk_student_course
    FOREIGN KEY(course_id)
    REFERENCES academic.courses(id)
);
```

##### Status:

* ENROLLED
* IN_PROGRESS
* COMPLETED
* FAILED

### student_course_attempts
```
CREATE TABLE enrollment.student_course_attempts (

    id UUID PRIMARY KEY,

    student_course_id UUID,

    attempt_number INT,

    final_grade NUMERIC,

    passed BOOLEAN,

    FOREIGN KEY(student_course_id)
    REFERENCES enrollment.student_courses(id)
);
```

### transcripts
```
CREATE TABLE enrollment.transcripts (

    id UUID PRIMARY KEY,

    student_id UUID,
    course_id UUID,

    final_grade NUMERIC,

    passed BOOLEAN,

    completed_at TIMESTAMP
);
```

### certificates
```
CREATE TABLE enrollment.certificates (

    id UUID PRIMARY KEY,

    student_id UUID,
    program_id UUID,

    issued_at TIMESTAMP,

    certificate_url TEXT
);
```

### student_status_history
```
CREATE TABLE enrollment.student_status_history (

    id UUID PRIMARY KEY,

    student_id UUID,

    status VARCHAR(20),

    changed_at TIMESTAMP
);
```

# EVALUATION DOMAIN

### evaluations
```
CREATE TABLE evaluation.evaluations (
    id UUID PRIMARY KEY,
    course_id UUID,
    type VARCHAR(50),
    created_at TIMESTAMP,

    FOREIGN KEY(course_id)
    REFERENCES academic.courses(id)
);
```

### questions
```
CREATE TABLE evaluation.questions (
    id UUID PRIMARY KEY,
    evaluation_id UUID,
    question_text TEXT,
    difficulty VARCHAR(20),

    FOREIGN KEY(evaluation_id)
    REFERENCES evaluation.evaluations(id)
);
```

### question_options
```
CREATE TABLE evaluation.question_options (
    id UUID PRIMARY KEY,
    question_id UUID,
    option_text TEXT,
    is_correct BOOLEAN,

    FOREIGN KEY(question_id)
    REFERENCES evaluation.questions(id)
);
```

### student_evaluations
```
CREATE TABLE evaluation.student_evaluations (
    id UUID PRIMARY KEY,
    student_id UUID,
    evaluation_id UUID,
    score NUMERIC,
    submitted_at TIMESTAMP,

    FOREIGN KEY(evaluation_id)
    REFERENCES evaluation.evaluations(id)
);
```

### answers
```
CREATE TABLE evaluation.answers (
    id UUID PRIMARY KEY,
    student_evaluation_id UUID,
    question_id UUID,
    answer_text TEXT,
    score NUMERIC,

    CONSTRAINT uq_student_question
    UNIQUE(student_evaluation_id, question_id),

    FOREIGN KEY(student_evaluation_id)
    REFERENCES student_evaluations(id),

    FOREIGN KEY(question_id)
    REFERENCES evaluation.questions(id)
);
```


# AI DOMAIN

### ai_prompts
```
CREATE TABLE ai.prompts (
    id UUID PRIMARY KEY,
    prompt_type VARCHAR(50),
    template TEXT
);
```

### ai_generations
```
CREATE TABLE ai.generations (
    id UUID PRIMARY KEY,
    prompt_id UUID,
    model VARCHAR(100),
    input TEXT,
    output TEXT,
    created_at TIMESTAMP
);
```

### embeddings
```
CREATE TABLE ai.embeddings (
    id UUID PRIMARY KEY,
    content TEXT,
    embedding VECTOR(1536)
);
```

#### (EXTENSION PGVECTOR)

### ai_evaluations
```
CREATE TABLE ai.evaluations (
    id UUID PRIMARY KEY,
    answer_id UUID,
    model_used VARCHAR(100),
    evaluation TEXT,
    score NUMERIC,

    FOREIGN KEY(answer_id)
    REFERENCES evaluation.answers(id)
);
```

# BILLING DOMAIN (SaaS B2B)

### plans
```
CREATE TABLE billing.plans (
    id UUID PRIMARY KEY,
    name VARCHAR(100),
    price_per_student NUMERIC
);
```

### subscriptions
```
CREATE TABLE billing.subscriptions (
    id UUID PRIMARY KEY,
    tenant_id UUID,
    plan_id UUID,
    start_date TIMESTAMP,

    FOREIGN KEY(tenant_id)
    REFERENCES core.tenants(id),

    FOREIGN KEY(plan_id)
    REFERENCES billing.plans(id)
);
```

### invoices
```
CREATE TABLE billing.invoices (
    id UUID PRIMARY KEY,
    tenant_id UUID,
    amount NUMERIC,
    status VARCHAR(20),

    FOREIGN KEY(tenant_id)
    REFERENCES core.tenants(id)
);
```

### payments
```
CREATE TABLE billing.payments (
    id UUID PRIMARY KEY,
    invoice_id UUID,
    provider VARCHAR(50),
    status VARCHAR(20),

    FOREIGN KEY(invoice_id)
    REFERENCES billing.invoices(id)
);
```


# ANALYTICS DOMAIN

### student_metrics
```
CREATE TABLE analytics.student_metrics (
    student_id UUID,
    engagement_score NUMERIC,
    last_active TIMESTAMP,

    PRIMARY KEY(student_id)
);
```

### course_metrics
```
CREATE TABLE analytics.course_metrics (
    course_id UUID,
    completion_rate NUMERIC,

    PRIMARY KEY(course_id)
);
```

### evaluation_metrics
```
CREATE TABLE analytics.evaluation_metrics (
    evaluation_id UUID,
    avg_score NUMERIC,

    PRIMARY KEY(evaluation_id)
);
```

# SECURITY DOMAIN

### audit_logs
```
CREATE TABLE analytics.audit_logs (
    id UUID PRIMARY KEY,
    user_id UUID,
    action TEXT,
    created_at TIMESTAMP
);
```

### login_history
```
CREATE TABLE analytics.login_history (
    id UUID PRIMARY KEY,
    user_id UUID,
    ip_address TEXT,
    login_at TIMESTAMP
);
```

# ROW LEVEL SECURITY

## ACTIVATE ISOLATION BY TENANT
```
ALTER TABLE identity.users ENABLE ROW LEVEL SECURITY;
```

## Policy:
```
CREATE POLICY tenant_policy
ON identity.users
USING (core.tenant_id = current_setting('app.tenant_id')::UUID);
```

# INDEXES

```
CREATE INDEX idx_users_tenant
ON identity.users(tenant_id);

CREATE INDEX idx_courses_tenant
ON academic.courses(tenant_id);

CREATE INDEX idx_questions_eval
ON evaluation.questions(evaluation_id);

CREATE INDEX idx_answers_eval
ON evaluation.answers(student_evaluation_id);

CREATE INDEX idx_enrollment_student
ON enrollment.enrollments(student_id);

CREATE INDEX idx_student_course
ON enrollment.student_courses(student_id);

CREATE INDEX idx_transcript_student
ON enrollment.transcripts(student_id);
```