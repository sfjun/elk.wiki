Welcome to the elk wiki!


[elasticsearch.yml]
node.name: master1

discovery.seed_hosts: ["127.0.0.1", "[::1]"]
#
# Bootstrap the cluster using an initial set of master-eligible nodes:
#
cluster.initial_master_nodes: ["서버ip"]


출처: https://kugancity.tistory.com/entry/elasticsearch-632-설치하기 [you've got to find what you love.]



■ logstash

1. 설치 : 압축해제 인터넷 참조

2. 설정
 -xxx.conf 파일 생성
 -input, filter, output 셋팅

 -filter 중 dissect, grok 방식 결정
  
3. 실행
   위치: logstash 폴더
   명령: bin/logstash -r -f xxx.conf  

4. 확인

■ x-pack 설치여부 확인
 $ curl -XGET localhost:9200/_xpack?pretty

  "build" : {
    "hash" : "de777fa",
    "date" : "2019-07-24T18:32:00.029751Z"
  },
  "license" : {...


■ filebeat multiline 처리: https://heodolf.tistory.com/23?category=897875
