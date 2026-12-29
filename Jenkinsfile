pipeline {
    agent { label 'agent_fitz' }

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    parameters {
        choice(
            name: 'SRODOWISKO',
            choices: ['TEST', 'PROD'],
            description: 'Środowisko docelowe (uruchomienie automatyczne z main wybiera TEST).'
        )
        string(
            name: 'WERSJA',
            defaultValue: '',
            description: 'Numer budowania paczki do wdrożenia na PROD (nie dotyczy ścieżki TEST).'
        )
    }

    environment {
        TEST_URL    = 'http://192.168.60.12'
        PROD_URL    = 'http://192.168.60.13'
        ALERT_EMAIL = 'marcelix2014@gmail.com'
    }

    stages {
        stage('Walidacja (TEST)') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                sh '''
                    set -euo pipefail
                    ansible-playbook --syntax-check -i inventory.yml wdrozenie_portalu.yml
                    ansible-lint wdrozenie_portalu.yml
                '''
            }
        }

        stage('Przygotowanie paczki (TEST)') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                script {
                    def shortCommit = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.PACK_COMMIT = shortCommit
                    env.PACK_ARCHIVE = "portal_fitz-b${env.BUILD_NUMBER}.tar.gz"
                    currentBuild.description = "TEST | b${env.BUILD_NUMBER} (${shortCommit})"
                }
                sh '''
                    set -euo pipefail
                    rm -rf paczka_test portal_fitz-b*.tar.gz
                    mkdir -p paczka_test
                    cp -r strona zadania inventory.yml ansible.cfg wdrozenie_portalu.yml paczka_test/

                    BUILD_DATA="$(date --iso-8601=seconds)"
                    export PACK_BUILD="${BUILD_NUMBER}"
                    export PACK_COMMIT
                    export BUILD_DATA
                    python3 - <<'PYEOF'
import json, os
dane = {
    "build": os.environ["PACK_BUILD"],
    "commit": os.environ["PACK_COMMIT"],
    "data": os.environ["BUILD_DATA"],
}
with open("paczka_test/strona/version.json", "w", encoding="utf-8") as f:
    json.dump(dane, f, indent=2, ensure_ascii=False)
    f.write(chr(10))
PYEOF

                    cat paczka_test/strona/version.json
                    tar -czf "${PACK_ARCHIVE}" -C paczka_test .
                '''
            }
        }

        stage('Wdrożenie na TEST') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                dir('paczka_test') {
                    ansiblePlaybook(
                        installation: 'ansible',
                        playbook: 'wdrozenie_portalu.yml',
                        inventory: 'inventory.yml',
                        credentialsId: 'deploy-ssh-key',
                        limit: 'test',
                        disableHostKeyChecking: true
                    )
                }
            }
        }

        stage('Test po wdrożeniu (TEST)') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                withEnv([
                    "TARGET_URL=${env.TEST_URL}",
                    "EXPECTED_BUILD=${env.BUILD_NUMBER}",
                    "EXPECTED_ENV=TEST"
                ]) {
                    sprawdzPortal()
                }
            }
        }

        stage('Archiwizacja artefaktu (TEST)') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                archiveArtifacts artifacts: "${env.PACK_ARCHIVE}", fingerprint: true, allowEmptyArchive: false
            }
        }

        stage('Pobranie paczki (PROD)') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                script {
                    def ver = (params.WERSJA ?: '').trim()
                    if (!(ver ==~ /^[0-9]+$/)) {
                        error "Dla SRODOWISKO=PROD podaj numer budowania (same cyfry) w parametrze WERSJA."
                    }
                    env.PROMO_VERSION = ver
                    env.PROMO_ARCHIVE = "portal_fitz-b${ver}.tar.gz"
                }
                sh 'rm -rf paczka_prod artefakt_prod && mkdir -p paczka_prod artefakt_prod'
                copyArtifacts(
                    projectName: env.JOB_NAME,
                    selector: specific(env.PROMO_VERSION),
                    filter: "${env.PROMO_ARCHIVE}",
                    target: 'artefakt_prod',
                    flatten: true,
                    optional: false
                )
                sh '''
                    set -euo pipefail
                    test -f "artefakt_prod/${PROMO_ARCHIVE}"
                    tar -xzf "artefakt_prod/${PROMO_ARCHIVE}" -C paczka_prod
                    test -f paczka_prod/strona/version.json
                    cat paczka_prod/strona/version.json
                '''
                script {
                    def metaBuild = sh(
                        script: "python3 -c \"import json; print(json.load(open('paczka_prod/strona/version.json'))['build'])\"",
                        returnStdout: true
                    ).trim()
                    def metaCommit = sh(
                        script: "python3 -c \"import json; print(json.load(open('paczka_prod/strona/version.json'))['commit'])\"",
                        returnStdout: true
                    ).trim()
                    if (metaBuild != env.PROMO_VERSION) {
                        error "Niezgodny numer budowania w version.json (${metaBuild} != ${env.PROMO_VERSION})."
                    }
                    env.PROMO_COMMIT = metaCommit
                    currentBuild.description = "PROD | <- b${env.PROMO_VERSION} (${env.PROMO_COMMIT})"
                }
            }
        }

        stage('Zatwierdzenie wdrożenia (PROD)') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                input(
                    message: "Czy wdrożyć na PROD paczkę z budowania #${env.PROMO_VERSION} (commit: ${env.PROMO_COMMIT})?",
                    ok: 'Wdróż na PROD'
                )
            }
        }

        stage('Wdrożenie na PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                dir('paczka_prod') {
                    ansiblePlaybook(
                        installation: 'ansible',
                        playbook: 'wdrozenie_portalu.yml',
                        inventory: 'inventory.yml',
                        credentialsId: 'deploy-ssh-key',
                        limit: 'prod',
                        disableHostKeyChecking: true
                    )
                }
            }
        }

        stage('Test po wdrożeniu (PROD)') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                withEnv([
                    "TARGET_URL=${env.PROD_URL}",
                    "EXPECTED_BUILD=${env.PROMO_VERSION}",
                    "EXPECTED_ENV=PROD"
                ]) {
                    sprawdzPortal()
                }
            }
        }
    }

    post {
        always {
            sh 'rm -rf paczka_test paczka_prod artefakt_prod portal_fitz-b*.tar.gz'
        }
        failure {
            emailext(
                to: "${env.ALERT_EMAIL}",
                subject: "[Jenkins] BŁĄD: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${params.SRODOWISKO})",
                body: """Nieudane uruchomienie potoku portal_fitz.

Zadanie: ${env.JOB_NAME}
Numer budowania: #${env.BUILD_NUMBER}
Środowisko: ${params.SRODOWISKO}
Wersja (PROD): ${params.WERSJA ?: '-'}
Link do logów: ${env.BUILD_URL}console
"""
            )
        }
    }
}

def sprawdzPortal() {
    sh '''
        set -euo pipefail
        for proba in $(seq 1 6); do
            echo "=== Próba ${proba}/6: ${TARGET_URL} ==="
            if python3 - <<'PYEOF'
import json, os, sys, urllib.request

base = os.environ["TARGET_URL"].rstrip("/")
exp_build = os.environ["EXPECTED_BUILD"]
exp_env = os.environ["EXPECTED_ENV"]

def get(path):
    with urllib.request.urlopen(base + path, timeout=5) as r:
        return r.status, r.read().decode("utf-8")

bledy = []

try:
    code, body = get("/")
    if code != 200:
        bledy.append(f"GET /: kod HTTP {code} (oczekiwano 200)")
    if "Fitz" not in body:
        bledy.append("GET /: treść nie zawiera nazwiska Fitz")
except Exception as e:
    bledy.append(f"GET /: {e}")

try:
    code, body = get("/health")
    if code != 200 or body.strip() != "OK":
        bledy.append(f"GET /health: kod={code}, treść={body.strip()!r} (oczekiwano OK)")
except Exception as e:
    bledy.append(f"GET /health: {e}")

try:
    code, body = get("/version.json")
    ver = json.loads(body)
    if code != 200 or str(ver.get("build", "")) != exp_build:
        bledy.append(f"GET /version.json: build={ver.get('build')!r} (oczekiwano {exp_build!r})")
except Exception as e:
    bledy.append(f"GET /version.json: {e}")

try:
    code, body = get("/srodowisko.json")
    srod = json.loads(body)
    if code != 200 or srod.get("srodowisko") != exp_env:
        bledy.append(f"GET /srodowisko.json: srodowisko={srod.get('srodowisko')!r} (oczekiwano {exp_env!r})")
except Exception as e:
    bledy.append(f"GET /srodowisko.json: {e}")

if bledy:
    for b in bledy:
        print("BŁĄD:", b)
    sys.exit(1)

print(f"OK: {base} -> HTTP 200, Fitz, health=OK, build={exp_build}, srodowisko={exp_env}")
PYEOF
            then
                exit 0
            fi
            if [ "${proba}" -lt 6 ]; then
                sleep 5
            fi
        done
        echo "Test po wdrożeniu nie powiódł się po 6 próbach."
        exit 1
    '''
}
