```mermaid
graph LR
    N0[main.py]
    N1[pytesseract]
    N0 --> N1
    N0[main.py]
    N2[PIL]
    N0 --> N2
    N0[main.py]
    N3[os]
    N0 --> N3
    N0[main.py]
    N4[google.generativeai]
    N0 --> N4
    N0[main.py]
    N5[dotenv]
    N0 --> N5
    N0[main.py]
    N6[pathlib]
    N0 --> N6
    N7[verify_auth_e2e.py]
    N8[requests]
    N7 --> N8
    N7[verify_auth_e2e.py]
    N9[json]
    N7 --> N9
    N7[verify_auth_e2e.py]
    N3[os]
    N7 --> N3
    N10[test_llm.py]
    N11[asyncio]
    N10 --> N11
    N10[test_llm.py]
    N12[app.services.llm_service]
    N10 --> N12
    N13[test_llm_direct.py]
    N11[asyncio]
    N13 --> N11
    N13[test_llm_direct.py]
    N12[app.services.llm_service]
    N13 --> N12
    N13[test_llm_direct.py]
    N14[traceback]
    N13 --> N14
    N15[test_analyze.py]
    N16[urllib.request]
    N15 --> N16
    N15[test_analyze.py]
    N17[urllib.error]
    N15 --> N17
    N15[test_analyze.py]
    N9[json]
    N15 --> N9
    N18[verify_key.py]
    N3[os]
    N18 --> N3
    N18[verify_key.py]
    N4[google.generativeai]
    N18 --> N4
    N18[verify_key.py]
    N5[dotenv]
    N18 --> N5
    N19[migrate_db.py]
    N20[sqlite3]
    N19 --> N20
    N19[migrate_db.py]
    N3[os]
    N19 --> N3
    N21[verify_backend_e2e.py]
    N3[os]
    N21 --> N3
    N21[verify_backend_e2e.py]
    N22[sys]
    N21 --> N22
    N21[verify_backend_e2e.py]
    N11[asyncio]
    N21 --> N11
    N21[verify_backend_e2e.py]
    N9[json]
    N21 --> N9
    N21[verify_backend_e2e.py]
    N23[fitz]
    N21 --> N23
    N21[verify_backend_e2e.py]
    N24[app.services.ocr_service]
    N21 --> N24
    N21[verify_backend_e2e.py]
    N12[app.services.llm_service]
    N21 --> N12
    N21[verify_backend_e2e.py]
    N25[app.config]
    N21 --> N25
    N26[env.py]
    N22[sys]
    N26 --> N22
    N26[env.py]
    N3[os]
    N26 --> N3
    N26[env.py]
    N27[logging.config]
    N26 --> N27
    N26[env.py]
    N28[sqlalchemy]
    N26 --> N28
    N26[env.py]
    N29[alembic]
    N26 --> N29
    N26[env.py]
    N25[app.config]
    N26 --> N25
    N26[env.py]
    N30[app.database]
    N26 --> N30
    N31[001_initial_schema.py]
    N32[typing]
    N31 --> N32
    N31[001_initial_schema.py]
    N29[alembic]
    N31 --> N29
    N31[001_initial_schema.py]
    N28[sqlalchemy]
    N31 --> N28
    N33[test_scoring.py]
    N22[sys]
    N33 --> N22
    N33[test_scoring.py]
    N3[os]
    N33 --> N3
    N33[test_scoring.py]
    N34[unittest]
    N33 --> N34
    N33[test_scoring.py]
    N35[app.services.scoring_engine]
    N33 --> N35
    N33[test_scoring.py]
    N36[app.models.schemas]
    N33 --> N36
    N37[test_audit.py]
    N22[sys]
    N37 --> N22
    N37[test_audit.py]
    N3[os]
    N37 --> N3
    N37[test_audit.py]
    N34[unittest]
    N37 --> N34
    N37[test_audit.py]
    N38[datetime]
    N37 --> N38
    N37[test_audit.py]
    N28[sqlalchemy]
    N37 --> N28
    N37[test_audit.py]
    N39[sqlalchemy.orm]
    N37 --> N39
    %% Graph truncated for readability
    click N0 href "./Gemini_File_QA/main.py" "View source file"
    click N7 href "./CarContractApp/verify_auth_e2e.py" "View source file"
    click N10 href "./CarContractApp/backend/test_llm.py" "View source file"
    click N13 href "./CarContractApp/backend/test_llm_direct.py" "View source file"
    click N15 href "./CarContractApp/backend/test_analyze.py" "View source file"
    click N18 href "./CarContractApp/backend/verify_key.py" "View source file"
    click N19 href "./CarContractApp/backend/migrate_db.py" "View source file"
    click N21 href "./CarContractApp/backend/verify_backend_e2e.py" "View source file"
    click N26 href "./CarContractApp/backend/alembic/env.py" "View source file"
    click N31 href "./CarContractApp/backend/alembic/versions/001_initial_schema.py" "View source file"
    click N33 href "./CarContractApp/backend/tests/test_scoring.py" "View source file"
    click N37 href "./CarContractApp/backend/tests/test_audit.py" "View source file"
```