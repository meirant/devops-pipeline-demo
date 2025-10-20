pipeline {
    agent any

    environment {
        // EC2 SSH Key ID（在 Jenkins Credentials 中设置的 ID）
        EC2_KEY_ID = 'ec2-devops-key'
        // EC2 公网 IP
        EC2_IP = '3.80.93.226'
        // EC2 用户名
        EC2_USER = 'ec2-user'
    }

    stages {
        // ------------------------
        // Level 1: 基础 Pipeline
        // ------------------------
        stage('Build') {
            steps {
                echo 'Building the project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to Production...'
            }
        }

        // ------------------------
        // Level 2: 监控生产服务器
        // ------------------------
        stage('Monitor Production Server') {
            steps {
                sshagent(['ec2-devops-key']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_IP} "
                        echo '===== CPU =====';
                        top -bn1 | head -n 5;
                        echo '===== Memory =====';
                        free -h;
                        echo '===== Disk =====';
                        df -h
                    "
                    """
                }
            }
        }

        // ------------------------
        // Level 3: 简单应用部署
        // ------------------------
        stage('Deploy Simple App') {
            steps {
                sshagent(['ec2-devops-key']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_IP} "
                        mkdir -p ~/devops-pipeline-demo;
                        cd ~/devops-pipeline-demo;
                        git pull || git clone https://github.com/meirant/devops-pipeline-demo.git .;
                        nohup python3 -m http.server 8080 > server.log 2>&1 &
                        echo 'Application deployed at http://${EC2_IP}:8080'
                    "
                    """
                }
            }
        }

        // ------------------------
        // Level 4: 修改触发构建
        // ------------------------
        stage('Trigger New Build') {
            steps {
                sshagent(['ec2-devops-key']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_IP} "
                        echo '# Level 4: Test auto-build' >> ~/devops-pipeline-demo/test.txt;
                        cd ~/devops-pipeline-demo;
                        git add test.txt;
                        git commit -m 'Trigger new build test';
                        git push origin main || echo 'Push failed (maybe no permission)';
                    "
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the logs for details.'
        }
    }
}
