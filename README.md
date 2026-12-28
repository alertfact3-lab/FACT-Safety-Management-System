# Incident Management System

## Database Schema


```mermaid
erDiagram
    %% ==========================================
    %% 1. ORGANISATION MANAGEMENT
    %% ==========================================

    PLANTS {
        bigint id PK
        varchar plant_code UK
        varchar plant_name
        boolean is_active
        timestamptz created_at
    }

    SECTIONS {
        bigint id PK
        bigint plant_id FK
        varchar section_name
        boolean is_active
    }

    DEPARTMENTS {
        bigint id PK
        bigint plant_id FK
        varchar department_name
        boolean is_active
    }

    EMPLOYEES {
        bigint id PK
        varchar employee_number UK
        varchar full_name
        varchar email
        varchar mobile_number
        varchar external_employee_id UK
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    EMPLOYEE_PLANT_ASSIGNMENTS {
        bigint id PK
        bigint employee_id FK
        bigint plant_id FK
        boolean is_active
        timestamptz assigned_at
    }

    EMPLOYEE_DEPARTMENT_ASSIGNMENTS {
        bigint id PK
        bigint employee_id FK
        bigint department_id FK
        boolean is_active
        timestamptz assigned_at
    }

    ROLES {
        bigint id PK
        varchar role_code UK
        varchar role_name
        text description
    }

    EMPLOYEE_ROLES {
        bigint id PK
        bigint employee_id FK
        bigint role_id FK
        bigint plant_id FK
        bigint department_id FK
        bigint assigned_by FK
        boolean is_active
        timestamptz assigned_at
    }

    PLANT_INCHARGE_ASSIGNMENTS {
        bigint id PK
        bigint plant_id FK
        bigint employee_id FK
        bigint assigned_by FK
        timestamptz assigned_at
        timestamptz relieved_at
        boolean is_active
    }

    %% ==========================================
    %% 2. AUTHENTICATION
    %% ==========================================

    OTP_VERIFICATIONS {
        bigint id PK
        bigint employee_id FK
        varchar otp_hash
        timestamptz expires_at
        integer attempts
        timestamptz verified_at
        timestamptz created_at
    }

    EMPLOYEE_SESSIONS {
        bigint id PK
        bigint employee_id FK
        varchar refresh_token_hash
        timestamptz expires_at
        timestamptz revoked_at
    }

    ADMIN_USERS {
        bigint id PK
        varchar username UK
        varchar password_hash
        boolean is_active
        timestamptz created_at
    }

    ADMIN_SESSIONS {
        bigint id PK
        bigint admin_id FK
        varchar refresh_token_hash
        timestamptz expires_at
        timestamptz revoked_at
    }

    %% ==========================================
    %% 3. INCIDENT REPORTING
    %% ==========================================

    INCIDENTS {
        bigint id PK
        varchar incident_number UK
        bigint incident_type_id FK
        bigint reported_by FK
        bigint plant_id FK
        bigint section_id FK
        timestamptz occurred_at
        text location_description
        text activity_description
        text description
        boolean immediate_action_taken
        text immediate_action_details
        text suggested_preventive_measures
        varchar shift
        varchar equipment
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    INCIDENT_TYPES {
        bigint id PK
        varchar type_code UK
        varchar type_name
        boolean is_active
    }

    INCIDENT_CATEGORIES {
        bigint id PK
        bigint incident_type_id FK
        varchar category_name
        boolean is_active
    }

    INCIDENT_CATEGORY_SELECTIONS {
        bigint id PK
        bigint incident_id FK
        bigint category_id FK
    }

    INCIDENT_TYPE_DETAILS {
        bigint id PK
        bigint incident_id FK
        jsonb type_specific_data
    }

    INCIDENT_ATTACHMENTS {
        bigint id PK
        bigint incident_id FK
        bigint uploaded_by FK
        varchar file_name
        varchar file_url
        varchar file_type
        timestamptz uploaded_at
    }

    INCIDENT_STATUS_HISTORY {
        bigint id PK
        bigint incident_id FK
        varchar previous_status
        varchar new_status
        bigint changed_by_employee FK
        bigint changed_by_admin FK
        text remarks
        timestamptz changed_at
    }

    %% ==========================================
    %% 4. INVESTIGATION MANAGEMENT
    %% ==========================================

    INVESTIGATIONS {
        bigint id PK
        bigint incident_id FK
        bigint lead_investigator_id FK
        bigint tool_type_id FK
        varchar investigation_status
        varchar severity_level
        integer rectification_days
        date due_date
        text summary
        timestamptz submitted_at
        timestamptz created_at
        timestamptz updated_at
    }

    INVESTIGATION_TOOL_TYPES {
        bigint id PK
        varchar tool_code UK
        varchar tool_name
        boolean is_active
    }

    INVESTIGATION_REVIEWS {
        bigint id PK
        bigint investigation_id FK
        bigint reviewed_by_admin FK
        varchar decision
        text remarks
        timestamptz reviewed_at
    }

    INVESTIGATION_SITE_VISITS {
        bigint id PK
        bigint investigation_id FK
        bigint visited_by FK
        timestamptz visit_time
        text observations
        text violator_details
        timestamptz created_at
    }

    SITE_VISIT_ATTACHMENTS {
        bigint id PK
        bigint site_visit_id FK
        varchar file_url
        varchar file_type
    }

    SITE_VISIT_PARTICIPANTS {
        bigint id PK
        bigint site_visit_id FK
        bigint employee_id FK
    }

    %% ==========================================
    %% 5. INVESTIGATION TOOL 1 - BBS
    %% ==========================================

    BBS_ANALYSES {
        bigint id PK
        bigint investigation_id FK
        text analysis_summary
    }

    BBS_BEHAVIORAL_CATEGORIES {
        bigint id PK
        varchar category_name
    }

    BBS_STATES_OF_MIND {
        bigint id PK
        varchar state_name
    }

    BBS_CRITICAL_ERRORS {
        bigint id PK
        varchar error_name
    }

    BBS_WORKPLACE_BARRIERS {
        bigint id PK
        varchar barrier_name
    }

    BBS_ANALYSIS_CATEGORIES {
        bigint id PK
        bigint bbs_analysis_id FK
        bigint category_id FK
    }

    BBS_ANALYSIS_STATES {
        bigint id PK
        bigint bbs_analysis_id FK
        bigint state_id FK
    }

    BBS_ANALYSIS_ERRORS {
        bigint id PK
        bigint bbs_analysis_id FK
        bigint error_id FK
    }

    BBS_ANALYSIS_BARRIERS {
        bigint id PK
        bigint bbs_analysis_id FK
        bigint barrier_id FK
    }

    BBS_ABC_ENTRIES {
        bigint id PK
        bigint bbs_analysis_id FK
        text antecedent
        text behavior
        text consequence
    }

    %% ==========================================
    %% 6. INVESTIGATION TOOL 2 - FIVE WHYS
    %% ==========================================

    FIVE_WHYS_ANALYSES {
        bigint id PK
        bigint investigation_id FK
        text root_cause
        text analysis_summary
    }

    FIVE_WHYS_STEPS {
        bigint id PK
        bigint analysis_id FK
        integer step_number
        text explanation
    }

    %% ==========================================
    %% 7. INVESTIGATION TOOL 3 - FISHBONE
    %% ==========================================

    FISHBONE_ANALYSES {
        bigint id PK
        bigint investigation_id FK
        text problem_statement
    }

    FISHBONE_CAUSES {
        bigint id PK
        bigint analysis_id FK
        varchar category
        bigint parent_cause_id FK
        text cause_description
    }

    %% ==========================================
    %% 8. INVESTIGATION TOOL 4 - HIRA
    %% ==========================================

    HIRA_ANALYSES {
        bigint id PK
        bigint investigation_id FK
        text activity_description
    }

    HIRA_HAZARDS {
        bigint id PK
        bigint analysis_id FK
        text hazard_description
        text possible_consequence
    }

    HIRA_RISK_ASSESSMENTS {
        bigint id PK
        bigint hazard_id FK
        varchar assessment_type
        integer likelihood
        integer severity
        integer risk_score
        varchar risk_level
    }

    HIRA_CONTROL_MEASURES {
        bigint id PK
        bigint hazard_id FK
        text control_description
        varchar control_type
    }

    %% ==========================================
    %% 9. INVESTIGATION TOOL 5 - FTA
    %% ==========================================

    FTA_ANALYSES {
        bigint id PK
        bigint investigation_id FK
        text top_event
        text analysis_summary
    }

    FTA_NODES {
        bigint id PK
        bigint analysis_id FK
        varchar node_type
        varchar gate_type
        text event_description
    }

    FTA_EDGES {
        bigint id PK
        bigint analysis_id FK
        bigint source_node_id FK
        bigint target_node_id FK
    }

    FTA_MINIMAL_CUT_SETS {
        bigint id PK
        bigint analysis_id FK
        jsonb cut_set_data
    }

    %% ==========================================
    %% 10. COMMON INVESTIGATION RECOMMENDATIONS
    %% ==========================================

    CORRECTIVE_ACTIONS {
        bigint id PK
        bigint investigation_id FK
        bigint source_tool_type_id FK
        text action_description
        varchar priority
        date target_date
        timestamptz created_at
    }

    CORRECTIVE_ACTION_DEPARTMENTS {
        bigint id PK
        bigint corrective_action_id FK
        bigint department_id FK
    }

    %% ==========================================
    %% 11. DEPARTMENT ASSIGNMENT
    %% ==========================================

    INCIDENT_DEPARTMENT_ASSIGNMENTS {
        bigint id PK
        bigint incident_id FK
        bigint department_id FK
        bigint recommended_by FK
        bigint assigned_supervisor_id FK
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    ASSIGNMENT_HISTORY {
        bigint id PK
        bigint assignment_id FK
        bigint previous_supervisor_id FK
        bigint new_supervisor_id FK
        bigint changed_by_admin FK
        text change_reason
        timestamptz changed_at
    }

    ASSIGNMENT_APPROVALS {
        bigint id PK
        bigint assignment_id FK
        bigint reviewed_by FK
        varchar decision
        text remarks
        timestamptz reviewed_at
    }

    ASSIGNMENT_ACTIONS {
        bigint id PK
        bigint assignment_id FK
        bigint corrective_action_id FK
    }

    %% ==========================================
    %% 12. RECTIFICATION
    %% ==========================================

    RECTIFICATION_SUBMISSIONS {
        bigint id PK
        bigint assignment_id FK
        bigint submitted_by FK
        text work_completed
        text remarks
        varchar status
        timestamptz submitted_at
    }

    RECTIFICATION_ATTACHMENTS {
        bigint id PK
        bigint submission_id FK
        varchar file_url
        varchar file_type
        bigint uploaded_by FK
    }

    %% ==========================================
    %% 13. SAFETY VERIFICATION
    %% ==========================================

    SAFETY_VERIFICATIONS {
        bigint id PK
        bigint assignment_id FK
        bigint rectification_submission_id FK
        bigint verified_by FK
        varchar decision
        text verification_remarks
        timestamptz verified_at
    }

    VERIFICATION_ATTACHMENTS {
        bigint id PK
        bigint verification_id FK
        varchar file_url
        varchar file_type
    }

    %% ==========================================
    %% 14. FINAL CLOSURE
    %% ==========================================

    CLOSURE_REVIEWS {
        bigint id PK
        bigint incident_id FK
        bigint reviewed_by FK
        varchar decision
        varchar return_to_stage
        text remarks
        timestamptz reviewed_at
    }

    %% ==========================================
    %% 15. ACCESS REQUESTS
    %% ==========================================

    ACCESS_REQUESTS {
        bigint id PK
        bigint incident_id FK
        bigint requested_by FK
        varchar requested_employee_number
        bigint requested_employee_id FK
        varchar requested_role
        text reason
        varchar status
        timestamptz created_at
    }

    ACCESS_REQUEST_REVIEWS {
        bigint id PK
        bigint access_request_id FK
        bigint reviewed_by_admin FK
        varchar decision
        text remarks
        timestamptz reviewed_at
    }

    INCIDENT_ACCESS {
        bigint id PK
        bigint incident_id FK
        bigint employee_id FK
        varchar access_role
        bigint granted_by_admin FK
        timestamptz granted_at
        timestamptz revoked_at
    }

    %% ==========================================
    %% 16. NOTIFICATIONS AND AUDIT
    %% ==========================================

    NOTIFICATIONS {
        bigint id PK
        bigint employee_id FK
        bigint admin_id FK
        bigint incident_id FK
        varchar notification_type
        text message
        timestamptz read_at
        timestamptz created_at
    }

    AUDIT_LOGS {
        bigint id PK
        bigint employee_id FK
        bigint admin_id FK
        bigint incident_id FK
        varchar action
        varchar entity_type
        bigint entity_id
        jsonb old_values
        jsonb new_values
        timestamptz created_at
    }

    %% ==========================================
    %% RELATIONSHIPS - ORGANISATION
    %% ==========================================

    PLANTS ||--o{ SECTIONS : contains
    PLANTS ||--o{ DEPARTMENTS : contains
    PLANTS ||--o{ EMPLOYEE_PLANT_ASSIGNMENTS : has
    EMPLOYEES ||--o{ EMPLOYEE_PLANT_ASSIGNMENTS : assigned

    DEPARTMENTS ||--o{ EMPLOYEE_DEPARTMENT_ASSIGNMENTS : has
    EMPLOYEES ||--o{ EMPLOYEE_DEPARTMENT_ASSIGNMENTS : assigned

    EMPLOYEES ||--o{ EMPLOYEE_ROLES : receives
    ROLES ||--o{ EMPLOYEE_ROLES : defines
    PLANTS o|--o{ EMPLOYEE_ROLES : scopes
    DEPARTMENTS o|--o{ EMPLOYEE_ROLES : scopes

    PLANTS ||--o{ PLANT_INCHARGE_ASSIGNMENTS : has_history
    EMPLOYEES ||--o{ PLANT_INCHARGE_ASSIGNMENTS : serves

    %% AUTHENTICATION

    EMPLOYEES ||--o{ OTP_VERIFICATIONS : receives
    EMPLOYEES ||--o{ EMPLOYEE_SESSIONS : owns
    ADMIN_USERS ||--o{ ADMIN_SESSIONS : owns

    %% INCIDENT

    EMPLOYEES ||--o{ INCIDENTS : reports
    PLANTS ||--o{ INCIDENTS : contains
    SECTIONS o|--o{ INCIDENTS : identifies
    INCIDENT_TYPES ||--o{ INCIDENTS : classifies
    INCIDENT_TYPES ||--o{ INCIDENT_CATEGORIES : defines
    INCIDENTS ||--o{ INCIDENT_CATEGORY_SELECTIONS : has
    INCIDENT_CATEGORIES ||--o{ INCIDENT_CATEGORY_SELECTIONS : selected
    INCIDENTS ||--o| INCIDENT_TYPE_DETAILS : has
    INCIDENTS ||--o{ INCIDENT_ATTACHMENTS : contains
    INCIDENTS ||--o{ INCIDENT_STATUS_HISTORY : tracks

    %% INVESTIGATION

    INCIDENTS ||--o| INVESTIGATIONS : has
    EMPLOYEES ||--o{ INVESTIGATIONS : investigates
    INVESTIGATION_TOOL_TYPES ||--o{ INVESTIGATIONS : selects
    INVESTIGATIONS ||--o{ INVESTIGATION_REVIEWS : reviewed
    ADMIN_USERS ||--o{ INVESTIGATION_REVIEWS : reviews

    INVESTIGATIONS ||--o{ INVESTIGATION_SITE_VISITS : includes
    EMPLOYEES ||--o{ INVESTIGATION_SITE_VISITS : conducts
    INVESTIGATION_SITE_VISITS ||--o{ SITE_VISIT_ATTACHMENTS : contains
    INVESTIGATION_SITE_VISITS ||--o{ SITE_VISIT_PARTICIPANTS : includes
    EMPLOYEES ||--o{ SITE_VISIT_PARTICIPANTS : participates

    %% BBS

    INVESTIGATIONS ||--o| BBS_ANALYSES : uses
    BBS_ANALYSES ||--o{ BBS_ANALYSIS_CATEGORIES : contains
    BBS_BEHAVIORAL_CATEGORIES ||--o{ BBS_ANALYSIS_CATEGORIES : selected

    BBS_ANALYSES ||--o{ BBS_ANALYSIS_STATES : contains
    BBS_STATES_OF_MIND ||--o{ BBS_ANALYSIS_STATES : selected

    BBS_ANALYSES ||--o{ BBS_ANALYSIS_ERRORS : contains
    BBS_CRITICAL_ERRORS ||--o{ BBS_ANALYSIS_ERRORS : selected

    BBS_ANALYSES ||--o{ BBS_ANALYSIS_BARRIERS : contains
    BBS_WORKPLACE_BARRIERS ||--o{ BBS_ANALYSIS_BARRIERS : selected

    BBS_ANALYSES ||--o{ BBS_ABC_ENTRIES : contains

    %% FIVE WHYS

    INVESTIGATIONS ||--o| FIVE_WHYS_ANALYSES : uses
    FIVE_WHYS_ANALYSES ||--|{ FIVE_WHYS_STEPS : contains

    %% FISHBONE

    INVESTIGATIONS ||--o| FISHBONE_ANALYSES : uses
    FISHBONE_ANALYSES ||--|{ FISHBONE_CAUSES : contains
    FISHBONE_CAUSES o|--o{ FISHBONE_CAUSES : parent_of

    %% HIRA

    INVESTIGATIONS ||--o| HIRA_ANALYSES : uses
    HIRA_ANALYSES ||--|{ HIRA_HAZARDS : identifies
    HIRA_HAZARDS ||--|{ HIRA_RISK_ASSESSMENTS : assessed_by
    HIRA_HAZARDS ||--o{ HIRA_CONTROL_MEASURES : controlled_by

    %% FTA

    INVESTIGATIONS ||--o| FTA_ANALYSES : uses
    FTA_ANALYSES ||--|{ FTA_NODES : contains
    FTA_ANALYSES ||--o{ FTA_EDGES : connects
    FTA_NODES ||--o{ FTA_EDGES : source
    FTA_NODES ||--o{ FTA_EDGES : target
    FTA_ANALYSES ||--o{ FTA_MINIMAL_CUT_SETS : calculates

    %% CORRECTIVE ACTIONS

    INVESTIGATIONS ||--o{ CORRECTIVE_ACTIONS : recommends
    INVESTIGATION_TOOL_TYPES ||--o{ CORRECTIVE_ACTIONS : originates
    CORRECTIVE_ACTIONS ||--o{ CORRECTIVE_ACTION_DEPARTMENTS : assigned_to
    DEPARTMENTS ||--o{ CORRECTIVE_ACTION_DEPARTMENTS : handles

    %% DEPARTMENT ASSIGNMENT

    INCIDENTS ||--o{ INCIDENT_DEPARTMENT_ASSIGNMENTS : requires
    DEPARTMENTS ||--o{ INCIDENT_DEPARTMENT_ASSIGNMENTS : responsible
    EMPLOYEES ||--o{ INCIDENT_DEPARTMENT_ASSIGNMENTS : recommended
    EMPLOYEES ||--o{ INCIDENT_DEPARTMENT_ASSIGNMENTS : assigned

    INCIDENT_DEPARTMENT_ASSIGNMENTS ||--o{ ASSIGNMENT_HISTORY : changes
    INCIDENT_DEPARTMENT_ASSIGNMENTS ||--o{ ASSIGNMENT_APPROVALS : reviewed
    EMPLOYEES ||--o{ ASSIGNMENT_APPROVALS : reviews

    INCIDENT_DEPARTMENT_ASSIGNMENTS ||--o{ ASSIGNMENT_ACTIONS : includes
    CORRECTIVE_ACTIONS ||--o{ ASSIGNMENT_ACTIONS : linked

    %% RECTIFICATION

    INCIDENT_DEPARTMENT_ASSIGNMENTS ||--o{ RECTIFICATION_SUBMISSIONS : receives
    EMPLOYEES ||--o{ RECTIFICATION_SUBMISSIONS : submits
    RECTIFICATION_SUBMISSIONS ||--o{ RECTIFICATION_ATTACHMENTS : contains

    %% VERIFICATION

    INCIDENT_DEPARTMENT_ASSIGNMENTS ||--o{ SAFETY_VERIFICATIONS : verified
    RECTIFICATION_SUBMISSIONS ||--o{ SAFETY_VERIFICATIONS : verifies
    EMPLOYEES ||--o{ SAFETY_VERIFICATIONS : conducts
    SAFETY_VERIFICATIONS ||--o{ VERIFICATION_ATTACHMENTS : contains

    %% CLOSURE

    INCIDENTS ||--o{ CLOSURE_REVIEWS : reviewed
    EMPLOYEES ||--o{ CLOSURE_REVIEWS : approves

    %% ACCESS

    INCIDENTS ||--o{ ACCESS_REQUESTS : receives
    EMPLOYEES ||--o{ ACCESS_REQUESTS : requests
    EMPLOYEES o|--o{ ACCESS_REQUESTS : identifies

    ACCESS_REQUESTS ||--o{ ACCESS_REQUEST_REVIEWS : reviewed
    ADMIN_USERS ||--o{ ACCESS_REQUEST_REVIEWS : reviews

    INCIDENTS ||--o{ INCIDENT_ACCESS : grants
    EMPLOYEES ||--o{ INCIDENT_ACCESS : accesses
    ADMIN_USERS ||--o{ INCIDENT_ACCESS : grants_access

    %% NOTIFICATIONS AND AUDIT

    EMPLOYEES o|--o{ NOTIFICATIONS : receives
    ADMIN_USERS o|--o{ NOTIFICATIONS : receives
    INCIDENTS o|--o{ NOTIFICATIONS : concerns

    EMPLOYEES o|--o{ AUDIT_LOGS : performs
    ADMIN_USERS o|--o{ AUDIT_LOGS : performs
    INCIDENTS o|--o{ AUDIT_LOGS : tracks
```
