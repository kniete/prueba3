pipeline {
    agent any

    environment {
        DEPLOY_DIR = "/opt/app-deploy"
        VENV_NAME = "venv"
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

        stage('4. Deploy (Simulado)') {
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
        success {
            echo "¡El pipeline finalizó correctamente!"
        }
        failure {
            echo "El pipeline falló durante la ejecución."
        }
    }
}