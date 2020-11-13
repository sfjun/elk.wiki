Welcome to the elk wiki!

■ elasticsearch
 1. 설치
 2. 설정: elasticsearch.yml(master node, data node, 검색 node 설정)
 3. 실행: bin/elasticsearch -d -p els.pid(-d: 데몬모드, -p: pid를 파일로 )
          bin/elasticsearch &(벡그라운드로 실행)
 [elasticsearch.yml]
  node.name: master1

  discovery.seed_hosts: ["127.0.0.1", "[::1]"]
  #
  # Bootstrap the cluster using an initial set of master-eligible nodes:
  #
  cluster.initial_master_nodes: ["서버ip"]
  출처: https://kugancity.tistory.com/entry/elasticsearch-632-설치하기 [you've got to find what you love.]


■ kibana
 1. 설치
 2. 설정: kibana.yml
 3. 실행: bin/kibana & (&: 벡그라운드로 실행)
 4. 확인: ps -ef | grep node
          curl "localhost:9200"        

■ logstash
 1. 설치 : 압축해제 인터넷 참조 
 2. 설정
   -xxx.conf 파일 생성
   -input, filter, output 셋팅
   -filter 중 dissect, grok 방식 결정
 3. 실행
    위치: logstash 폴더
    명령: bin/logstash -r -f xxx.conf (shell이 죽어도 상시 운영중) 
 4. 확인
 - x-pack 설치여부 확인
 $ curl -XGET localhost:9200/_xpack?pretty
  "build" : {
    "hash" : "de777fa",
    "date" : "2019-07-24T18:32:00.029751Z"
  },
  "license" : {...

■ filebeat 
 1. 설치
 2. 설정 : filebeat.yml(log, path, ip ...) 
 3. 실행  bin/filebeat -c filebeat.yml -d publish &(background 실행) 
 - filebeat multiline 처리: https://heodolf.tistory.com/23?category=897875

키바나 사용 예제 모음
https://www.tutorialspoint.com/kibana/kibana_quick_guide.htm

엘라스틱 keystore 인증
http://kangmyounghun.blogspot.com/2019/10/keystore.html

Elastic Stack (Kibana, Logstash 및 Beats 포함)을 보호하는 방법
https://blog.pythian.com/how-to-secure-your-elastic-stack-plus-kibana-logstash-and-beats/


Elasticsearch, Kibana, Beats, Logstash의 보안을 유지하기 위한 SSL, TLS, HTTPS 구성
https://www.elastic.co/kr/blog/configuring-ssl-tls-and-https-to-secure-elasticsearch-kibana-beats-and-logstash
