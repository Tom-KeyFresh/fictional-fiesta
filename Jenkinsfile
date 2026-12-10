pipeline{
    agent any
    // environment{
    //NGINX_IMAGE = "dfbdfbdfbdfbdfbbdf"}
    // parameters{}
    // options{
    //    timestamps()
    //    timeout()}

    stages{
        stage("make a directory"){
            options{
                retry(2)
            }
            steps{
                sh """
                    if [ ! -d test ]; then
                    mkdir test
                    else
                        echo "not built"
                        fi
                """
            }
        }
        stage("Add a file to directory"){
            steps{
                sh "touch test/file1.txt"
            }
        }
    }
    post {
        always{
            archiveArtifacts artifacts: 'test/file1.txt', allowEmptyArchive: true
        }
    }

}
