pipeline{
    agent any

    options{
        buildDiscarder(logRotator(numToKeepStr: '5'))
        disableConcurrentBuilds()
    }

    triggers{
        githubPush()
    }
    
    environment{
        TOMCAT_SERVERIP = "54.85.70.130"
        TOMCAT_SERVER_SSH_USER = "ec2-user"
    }
    tools {
        maven 'Maven_3.9.16'
    }

    
    stages{
        
        stage("Git Clone"){
            steps{ //clone git repo
                            git branch: 'development', credentialsId: 'GithubToken', url: 'https://github.com/ashwinishahu04/student-reg-webapp.git'
            }
        }
        
        stage("Maven Build"){
            steps{
                sh "echo $PATH"
                sh "mvn clean package"    
            }
        }
        stage("Sonar Scan"){
            steps{
                withSonarQubeEnv('SonarqubeServer') {
                        sh "mvn sonar:sonar"
                    }
                }
                     }
        stage("WaitForSonarQubeQualityGate"){
            steps{
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        
        stage("Upload package to Nexus"){
            steps{
                sh "mvn clean deploy"
            }
        }
        
        stage("Deploy to Tomcat"){
            steps{
                sshagent(credentials: ['Tomcat_Server_SSH'], executable: '') {
    // some block
                    sh """ssh -o StrictHostKeyChecking=no ${TOMCAT_SERVER_SSH_USER}@${TOMCAT_SERVERIP} sudo systemctl stop tomcat
                     ssh -o StrictHostKeyChecking=no ${TOMCAT_SERVER_SSH_USER}@${TOMCAT_SERVERIP} sudo rm /opt/tomcat/webapps/student-reg-webapp*.war || true
                     ssh -o StrictHostKeyChecking=no ${TOMCAT_SERVER_SSH_USER}@${TOMCAT_SERVERIP} sudo rm -rf /opt/tomcat/webapps/student-reg-webapp*.war || true
                     scp -o StrictHostKeyChecking=no target/student-reg-webapp.war ${TOMCAT_SERVER_SSH_USER}@${TOMCAT_SERVERIP}:/opt/tomcat/webapps/student-reg-webapp.war
                     ssh -o StrictHostKeyChecking=no ${TOMCAT_SERVER_SSH_USER}@${TOMCAT_SERVERIP} sudo systemctl start tomcat"""
                }            
            }
        }
    }
    
    post {

    always{
        script{
            def buildStatus = currentBuild.result ?: 'SUCCESS'
        sendEmail(buildStatus)
        }
    }

    }
}
def sendEmail(String buildStatus) {

    String subject = "${env.JOB_NAME} - Build #${env.BUILD_NUMBER} - ${buildStatus}"
    String body = """<!DOCTYPE html>
    <html>
            <body style="font-family: Arial, sans-serif; color: #222;">

                <div style="max-width: 600px; margin: 20px auto;">

                    <div style="background-color: #f1f2f4;
                                padding: 20px 12px;
                                border-bottom: 3px solid #ccc;">
                        <h2 style="margin: 0; font-size: 24px;">
                            Jenkins Build Report
                        </h2>
                    </div>

                    <div style="padding: 20px 0; font-size: 16px;">

                        <p>
                            <b>Job:</b> ${env.JOB_NAME}
                        </p>

                        <p>
                            <b>Build Number:</b> #${env.BUILD_NUMBER}
                        </p>

                      <p>
                            <b>Status:</b>
                            <span style="color: red; font-weight: bold;">
                                ${buildStatus}
                            </span>
                        </p>

                        <p>
                            Check the full console output
                            <a href="${env.BUILD_URL}console"
                               style="color: #0645ad;">
                                here
                            </a>.
                        </p>

                    </div>
                </div>

            </body>
            </html>"""
            
        String recipient = 'ashwinishahu04@gmail.com'
        emailext body: body, subject: subject, to: recipient, mimeType: 'text/html'
        }