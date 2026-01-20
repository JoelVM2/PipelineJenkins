pipeline {
    agent any

    environment {
        APP = 'APP'
        ENTORNO='DEV'
        MENSAJE= 'Hola Wenas'
    }

    stages {
        stage('Info') {
            steps {
                echo "ENTORNO=${env.ENTORNO}"
                echo "MENSAJE=${env.MENSAJE}"
                bat 'echo %JOB_NAME%'
                bat 'echo %BUILD_NUMBER%'
            }
        }

        stage('Aprobacion') {
            steps {
                input message: "¿Continuar?", ok: 'Continuar'
            }
        }

        stage('Simular despliegue') {
            steps {
                echo "Desplegando..."
            }
        }
    }

    post {
        success {
            echo "OK: build exitoso."
        }
        failure {
            echo "ERROR: build fallido."
        }
        aborted {
            echo "CANCELADO: se abortó en el input o manualmente."
        }
        always {
            echo "FIN: este bloque siempre se ejecuta."
        }
    }
}
