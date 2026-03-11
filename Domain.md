# Multi-Tenant Domain

# DOMAINS
```
CREATE SCHEMA core;
CREATE SCHEMA identity;
CREATE SCHEMA academic;
CREATE SCHEMA learning;
CREATE SCHEMA evaluation;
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
CREATE TABLE modules (
    id UUID PRIMARY KEY,
    course_id UUID,
    title VARCHAR(255),
    order_index INT,

    FOREIGN KEY(course_id)
    REFERENCES courses(id)
);
```

### lessons
```
CREATE TABLE lessons (
    id UUID PRIMARY KEY,
    module_id UUID,
    title VARCHAR(255),
    content TEXT,

    FOREIGN KEY(module_id)
    REFERENCES modules(id)
);
```

### lesson_resources
```
CREATE TABLE lesson_resources (
    id UUID PRIMARY KEY,
    lesson_id UUID,
    resource_type VARCHAR(50),
    url TEXT,

    FOREIGN KEY(lesson_id)
    REFERENCES lessons(id)
);
```

##### Types:

* VIDEO
* PDF
* ARTICLE
* LINK

### lesson_progress
```
CREATE TABLE lesson_progress (
    student_id UUID,
    lesson_id UUID,
    completed BOOLEAN,

    PRIMARY KEY(student_id, lesson_id),

    FOREIGN KEY(lesson_id)
    REFERENCES lessons(id)
);
```

# ENROLLMENT DOMAIN

### enrollments
```
CREATE TABLE enrollments (
    id UUID PRIMARY KEY,
    student_id UUID,
    program_id UUID,
    enrolled_at TIMESTAMP,

    FOREIGN KEY(program_id)
    REFERENCES programs(id)
);
```

### student_courses
```
CREATE TABLE student_courses (
    id UUID PRIMARY KEY,
    student_id UUID,
    course_id UUID,
    status VARCHAR(20),

    FOREIGN KEY(course_id)
    REFERENCES courses(id)
);
```

##### Status:

* ENROLLED
* IN_PROGRESS
* COMPLETED
* FAILED


# EVALUATION DOMAIN

### evaluations
```
CREATE TABLE evaluations (
    id UUID PRIMARY KEY,
    course_id UUID,
    type VARCHAR(50),
    created_at TIMESTAMP,

    FOREIGN KEY(course_id)
    REFERENCES courses(id)
);
```

### questions
```
CREATE TABLE questions (
    id UUID PRIMARY KEY,
    evaluation_id UUID,
    question_text TEXT,
    difficulty VARCHAR(20),

    FOREIGN KEY(evaluation_id)
    REFERENCES evaluations(id)
);
```

### question_options
```
CREATE TABLE question_options (
    id UUID PRIMARY KEY,
    question_id UUID,
    option_text TEXT,
    is_correct BOOLEAN,

    FOREIGN KEY(question_id)
    REFERENCES questions(id)
);
```

### student_evaluations
```
CREATE TABLE student_evaluations (
    id UUID PRIMARY KEY,
    student_id UUID,
    evaluation_id UUID,
    score NUMERIC,
    submitted_at TIMESTAMP,

    FOREIGN KEY(evaluation_id)
    REFERENCES evaluations(id)
);
```

### answers
```
CREATE TABLE answers (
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
    REFERENCES questions(id)
);
```


# AI DOMAIN

### ai_prompts
```
CREATE TABLE ai_prompts (
    id UUID PRIMARY KEY,
    prompt_type VARCHAR(50),
    template TEXT
);
```

### ai_generations
```
CREATE TABLE ai_generations (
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
CREATE TABLE embeddings (
    id UUID PRIMARY KEY,
    content TEXT,
    embedding VECTOR(1536)
);
```

#### (EXTENSION PGVECTOR)

### ai_evaluations
```
CREATE TABLE ai_evaluations (
    id UUID PRIMARY KEY,
    answer_id UUID,
    model_used VARCHAR(100),
    evaluation TEXT,
    score NUMERIC,

    FOREIGN KEY(answer_id)
    REFERENCES answers(id)
);
```

# BILLING DOMAIN (SaaS B2B)

### plans
```
CREATE TABLE plans (
    id UUID PRIMARY KEY,
    name VARCHAR(100),
    price_per_student NUMERIC
);
```

### subscriptions
```
CREATE TABLE subscriptions (
    id UUID PRIMARY KEY,
    tenant_id UUID,
    plan_id UUID,
    start_date TIMESTAMP,

    FOREIGN KEY(tenant_id)
    REFERENCES tenants(id),

    FOREIGN KEY(plan_id)
    REFERENCES plans(id)
);
```

### invoices
```
CREATE TABLE invoices (
    id UUID PRIMARY KEY,
    tenant_id UUID,
    amount NUMERIC,
    status VARCHAR(20),

    FOREIGN KEY(tenant_id)
    REFERENCES tenants(id)
);
```

### payments
```
CREATE TABLE payments (
    id UUID PRIMARY KEY,
    invoice_id UUID,
    provider VARCHAR(50),
    status VARCHAR(20),

    FOREIGN KEY(invoice_id)
    REFERENCES invoices(id)
);
```


# ANALYTICS DOMAIN

### student_metrics
```
CREATE TABLE student_metrics (
    student_id UUID,
    engagement_score NUMERIC,
    last_active TIMESTAMP,

    PRIMARY KEY(student_id)
);
```

### course_metrics
```
CREATE TABLE course_metrics (
    course_id UUID,
    completion_rate NUMERIC,

    PRIMARY KEY(course_id)
);
```

### evaluation_metrics
```
CREATE TABLE evaluation_metrics (
    evaluation_id UUID,
    avg_score NUMERIC,

    PRIMARY KEY(evaluation_id)
);
```

# SECURITY DOMAIN

### audit_logs
```
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    user_id UUID,
    action TEXT,
    created_at TIMESTAMP
);
```

### login_history
```
CREATE TABLE login_history (
    id UUID PRIMARY KEY,
    user_id UUID,
    ip_address TEXT,
    login_at TIMESTAMP
);
```

# ROW LEVEL SECURITY

## ACTIVATE ISOLATION BY TENANT
```
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
```

## Policy:
```
CREATE POLICY tenant_policy
ON users
USING (tenant_id = current_setting('app.tenant_id')::UUID);
```

# INDEXES

```
CREATE INDEX idx_users_tenant
ON users(tenant_id);

CREATE INDEX idx_courses_tenant
ON courses(tenant_id);

CREATE INDEX idx_questions_eval
ON questions(evaluation_id);

CREATE INDEX idx_answers_eval
ON answers(student_evaluation_id);
```