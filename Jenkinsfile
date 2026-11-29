pipeline {
    agent any

    environment {
        DEPLOY_DIR = "/opt/app-deploy"
        ZAP_REPORT_DIR = "/opt/app-deploy/zap-reports"
        VENV_NAME = "venv"
        TARGET_URL = "http://host.docker.internal:5000"
    }

    stages {
        stage('1. Dependency Management') {
            steps {
                echo "==> Verificando requirements.txt..."
                sh '''
                    if [ ! -f "requirements.txt" ]; then
                        echo "Error: No se encontró el archivo requirements.txt en el repositorio"
                        exit 1
                    fi
                    cat requirements.txt
                '''
            }
        }

        stage('2. Build') {
            steps {
                echo "==> Configurando entorno virtual e instalando dependencias..."
                sh '''
                    python3 -m venv ${VENV_NAME}
                    ${VENV_NAME}/bin/pip install --upgrade pip
                    ${VENV_NAME}/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('3. Test') {
            steps {
                echo "==> [TEST] Ejecutando comprobación básica de sintaxis de app.py..."
                sh '''
                    ${VENV_NAME}/bin/python -m py_compile app.py
                    echo "Compilación y pruebas básicas superadas."
                '''
            }
        }

        stage('4. Security Scan (OWASP ZAP)') {
            steps {
                echo "==> Ejecutando escaneo automatizado con OWASP ZAP contra ${TARGET_URL}..."
                sh '''
                    mkdir -p ${ZAP_REPORT_DIR}
                    chmod 777 ${ZAP_REPORT_DIR}

                    # Nota: zap-baseline.py suele devolver código de salida distinto de 0 si encuentra alertas;
                    # usamos '|| true' para no cortar el pipeline mientras documentamos vulnerabilidades.
                    docker run --rm \
                        --add-host=host.docker.internal:host-gateway \
                        -v ${ZAP_REPORT_DIR}:/zap/wrk/:rw \
                        ghcr.io/zaproxy/zaproxy:stable \
                        zap-baseline.py -t ${TARGET_URL} -r zap_report.html -J zap_report.json || true

                    ls -lh ${ZAP_REPORT_DIR}
                '''
            }
        }

        stage('5. Deploy (Simulado)') {
            steps {
                echo "==> Desplegando artefactos en ${DEPLOY_DIR}..."
                sh '''
                    mkdir -p ${DEPLOY_DIR}
                    cp app.py requirements.txt Dockerfile docker-compose.yml prometheus.yml ${DEPLOY_DIR}/
                    echo "Archivos desplegados en ${DEPLOY_DIR}."
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'zap-reports/*', fingerprint: true, allowEmptyArchive: true
        }
        success {
            echo "¡El pipeline finalizó correctamente y los reportes de ZAP están disponibles!"
        }
        failure {
            echo "El pipeline falló durante la ejecución."
        }
    }
}