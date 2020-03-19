### 개요
- 분산 서버의 로그들을 수집해 중앙 저장소에 저장하고 리포팅 툴을 이용해 시각화된 결과를 볼 수 있다.
- 장표
  - [로그 수집 및 분석.pptx](https://oss.navercorp.com/maps-platform/talk/files/86883/default.pptx)

### 아키텍처
  - Fluentd(로그 수집기)로 각 서버의 애플리케이션에서 로그를 수집해 로그 저장소로 보낸다.
  - ElasticSearch(로그 저장소)에 로그 데이터들을 저장한다.
  - Kibana(리포팅)로 ElasticSearch에 저장된 로그들을 읽어와 시각화하여 보여준다.

### 설치 및 세팅
#### Fluentd
- root 권한이 필요하기 때문에 irteamsu로 로그인 후 진행
- td-agent 설치
  - sudo curl -L https://toolbelt.treasuredata.com/sh/install-redhat-td-agent3.sh | sh
- 플러그인 설치
  - ElasticSearch 플러그인
    - sudo /usr/sbin/td-agent-gem install fluent-plugin-elasticsearch
  - geoip 플러그인 (필요한 경우 설치)
    - sudo yum install geoip-devel --enablerepo=epel
    - sudo /usr/sbin/td-agent-gem install fluent-plugin-geoip
- 설정 파일 수정
  - sudo vi /etc/td-agent/td-agent.conf
  ```sh
  # collecting nginx access log
  <source>
      @type tail
      format nginx
      path /home1/irteam/logs/nginx/access.log
      tag nginx.access
      pos_file /var/log/td-agent/nginx.pos
  </source>

  # add geoip record
  <filter nginx.access>
      @type geoip
      @log_level info

      geoip_lookup_keys remote
      <record>
          city            ${city.names.en["remote"]}
          latitude        ${location.latitude["remote"]}
          longitude       ${location.longitude["remote"]}
          country         ${country.iso_code["remote"]}
          country_name    ${country.names.en["remote"]}
          location_array  '[${location.longitude["remote"]},${location.latitude["remote"]}]'
      </record>
      skip_adding_null_record true
  </filter>

  # forwarding to elasticsearch plugin
  <match nginx.access>
      @type elasticsearch
      @log_level info
      logstash_format true
      logstash_prefix evtp-1
      logstash_dateformat %Y.%m.%d
      utc_index false
      type_name nginx-access
      host atlas-test.ppr2.io.navercorp.com
      port 10200
      #flush_interval 10
  </match>
  ```
    - 수정할 필드
      - nginx access log 경로
      - geoip 플러그인 사용 여부
      - logstash_prefix
      - elastic search host & port
    - 주의: host에 protocol 붙이지 말 것

- td-agent의 권한 문제가 생길 때 처리
  - sudo chmod 755 /home1/irteam 

- Elastic search mapping 추가
  - 인덱스 명을 적절하게 정의한다면, mapping template을 한 번만 추가하면 된다.
  - sudo vi /etc/td-agent/mapping.json
  ```json
  {
      "template": "evtp-*",
      "mappings": {
          "_default_": {
              "properties" : {
                  "remote": {"type": "ip"},
                  "size": {"type": "long"},
                  "response": {"type": "double"},
                  "location_array": { "type": "geo_point"}
              }
          }
      }
  }
  ```
    - template: 인덱스 prefix
    - properties에 타입 명시할 필드 추가
  - curl -XPUT 'atlas-test.ppr2.io.navercorp.com:10200/_template/{index}' -H 'Content-Type: application/json' -d @/etc/td-agent/mapping.json
    - {index}: ElasticSearch에 저장할 인덱스 명 (ex: evtp)

- Fluentd 명령어
  - 실행
    - sudo /etc/init.d/td-agent start
  - 상태 확인
    -  sudo /etc/init.d/td-agent status
  - 재시작
    - sudo /etc/init.d/td-agent restart
  - 중지
    - sudo /etc/init.d/td-agent stop
  - 로그 확인
    - sudo tail -f /var/log/td-agent/td-agent.log

#### Elastic Search
- ES Farm
  - https://map-platform.pasta.navercorp.com/es/

- Elastic Search 명령어
  - 상태 확인
    - curl atlas-test.ppr2.io.navercorp.com:10200
  - Mapping 확인
    - curl atlas-test.ppr2.io.navercorp.com:10200/_mapping?pretty
    - curl atlas-test.ppr2.io.navercorp.com:10200/evtp-1-*/_mapping?pretty
  - Document 검색
    - curl 'atlas-test.ppr2.io.navercorp.com:10200/evtp-1-*/_search?pretty'
    - curl 'atlas-test.ppr2.io.navercorp.com:10200/evtp-1-*/_search?q=code:200&pretty'
  - Index 삭제
    - curl -XDELETE 'atlas-test.ppr2.io.navercorp.com:10200/poi-event-test-%25%7Bdate%7D?pretty'
    - curl 특수문자 처리
      - %: %25
      - {: %7B
      - }: %7D
- 주의
  - curl 명령어 뒤 HTTP 메소드 대소문자 구분 (대문자로 써야 함)
    - 제대로 된 사용: curl -XGET, -XPUT, -XPOST, -XDELETE
    - 에러 발생: curl -XGet, -Xput, -XPost, -XDeLeTe

#### Kibana
- Discover
  - 데이터를 검색할 수 있는 메뉴
  ![image](https://media.oss.navercorp.com/user/10347/files/4199966a-f265-11e8-8663-00be50ceb93d)
    - 1: 검색할 index pattern을 선택한다.
    - 2: GUI 환경으로 필터를 추가해 Elasticsearch 쿼리를 추가할 수 있다.
    - 3: 쿼리 표시줄에 Elasticsearch 쿼리를 직접 입력해 데이터를 검색할 수 있다.
      - Query Syntax: https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
    - 4: 시간 변경 및 적용된 index pattern, 쿼리, 필터 등을 저장하거나 공유할 수 있다.
- Visualize
  - 데이터를 그래프로 볼 수 있는 메뉴
  ![image](https://media.oss.navercorp.com/user/10347/files/932bcd72-f265-11e8-817d-0ce4eb8e3f2b)
  - 종류: Area, Bar, Line, Pie, Data Table, Metric, Coordinate Map, ...
  - Aggregation
    - Date Histogram
      - 역할: Date Field의 Histgram 각 구간으로 Bucket 생성
      - 데이터 타입: Date
      - 주요 옵션
        - Interval: 구간을 얼마나 잘게 나눌지 설정 (자동, 밀리초, 초, 분, 시, 일, 주, 월, custtom)

    - Date Range
      - 역할: 각 Date 구간의 시작과 끝 점을 설정하여 Bucket 생성
      - 데이터 타입: Date
      - 주요 옵션
        - From: 구간 시작 날짜
        - To: 구간 끝 날짜

    - Histogram
      - 역할: Number Field의 각 구간으로 Bucket 생성
      - 데이터 타입: Number
      - 주요 옵션
        - Interval: 각 구간 간격 설정

    - Range
      - 역할: 옵션으로 설정한 Number Field의 각 구간으로 Bucket 생성
      - 데이터 타입: Number
      - 주요 옵션
        - From: 구간 시작 값
        - To: 구간 끝 값

    - Terms
      - 역할: 선택한 Term을 기준으로 Bucket 생성
      - 데이터 타입: Date, Number, IP, String
      - 주요 옵션
        - Field: 적용할 필드 선택
        - Order by: 필드 값들을 어떤 기준으로 정렬할 것인지 설정 
        - Order: Order by된 값들을 오름차순 또는 내림차순으로 할 것인지 설정
        - Size: Bucket 개수 결정

    - Significant Terms
      - 역할: Background 대비 선택한 Foreground에서 특별한 Term으로 Bucket 생성
      - 데이터 타입: String
      - 주요 옵션
        - Size: Bucket 몇 개 생성할지 결정

    - Filters
      - 역할: Query String으로 작성한 조건을 만족하는 Bucket 생성
      - 데이터 타입: *

    - Geo Hash
      - 역할: Geo Point 필드의 각 Centroid로 Bucket 생성
      - 데이터 타입: Geo Point
      - 주요 옵션
        - Precision: Centroid에서 얼마나 가까이/멀리까지 묶을지 결정 (작으면 많이 묶인다)

    - IPv4
      - 역할: IP값의 범위/성격으로 Bucket 생성
      - 데이터 타입: IP
      - 주요 옵션
        - Use From/To
          - From: 구간 내 가장 작은 IP 주소값
          - To: 구간 내 가장 큰 IP 주소값
        - Use CIDR Masks
          - Mask: CIDR mask 설정

- Dashboard
  - 위에서 만든 Discover, Visualize 조각들을 모아 대쉬보드를 구성한다.
  - 각 조각들은 레이아웃을 자유롭게 움직이거나 축소/확장할 수 있다.