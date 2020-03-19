### Index 관리를 위한 Elastic Search Curator
- 문서: https://www.elastic.co/guide/en/elasticsearch/client/curator/current/index.html
- Elastic Search의 인덱스 또는 스냅샷을 관리하기 위한 툴로써 인덱스 create, delete, close/open, merge, rollover, snapshot 등을 지원한다.
- Curator는 curator_cli로 Singleton Command Line Interface도 지원을 하고, yml 기반의 액션을 수행할 수 있는 기본 Command Line Interface도 지원을 한다.
  - 유지 보수를 위해 기본 Command Line Interface 사용을 권장한다.

#### Curator 설치 방법
- 참고: https://www.elastic.co/guide/en/elasticsearch/client/curator/current/installation.html
1. Signing key
  `sudo rpm --import https://packages.elastic.co/GPG-KEY-elasticsearch`

2. Repository configuration
  `sudo vi /etc/yum.repos.d/curator.repo`
   - repo 작성
   ```
   [curator-5]
   name=CentOS/RHEL 7 repository for Elasticsearch Curator 5.x packages
   baseurl=https://packages.elastic.co/curator/5/centos/7
   gpgcheck=1
   gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
   enabled=1
   ```

3. Binary package installation
  `sudo yum install elasticsearch-curator`

#### Curator 실행
1. Curator 설정 파일 추가
  `sudo vi /etc/td-agent/curator-config.yml`
   - yml 작성 (host, port)
   ```
   ---
   client:
     hosts:
       - atlas-test.ppr2.io.navercorp.com
     port: 10200
     use_ssl: False
     ssl_no_validate: False
     timeout: 30
     master_only: False
   ```

2. 5일전~3일전 인덱스를 Warm 노드로 이동 & 365일 뒤 인덱스 삭제 yml 파일 추가
  `sudo vi /etc/td-agent/manage_indices.yml`
  - yml 작성 (filter prefix, expire date)
  ```
  ---
  actions:
    1:
      action: delete_indices
      description: >-
        Delete indices older than 365 days (based on index name), for evtp- prefixed indices.
      options:
        ignore_empty_list: True
      filters:
      - filtertype: pattern
        kind: prefix
        value: evtp-
      - filtertype: age
        source: name
        direction: older
        timestring: '%Y.%m.%d'
        unit: days
        unit_count: 365
    2:
      action: allocation
      description:  Apply shard allocation routing to 'require' 'box_type=warm' for hot node setup for evtp- indices older than 3 days, based on index_creation date
      options:
        key: box_type
        value: warm
        allocation_type: require
        ignore_empty_list: True 
      filters:
      - filtertype: pattern
        kind: prefix
        value: evtp-
      - filtertype: period
        period_type: relative
        source: name
        timestring: '%Y.%m.%d'
        range_from: -5
        range_to: -3
        unit: days

  ```

3. Curator 실행
   - 실행 명령어 포맷: `curator [--config CONFIG.YML] [--dry-run] ACTION_FILE.YML`
     - --config 옵션은 ElasticSearch의 host, port 등 설정 정보를 입력한다. (기본값: /home/username/.curator/curator.yml)
     - --dry-run 옵션은 ACTION_FILE.YML 파일을 시뮬레이팅 해보는 것으로 실제 변경되는 것은 아니고 실행되었을 때의 결과를 보여준다.
   - 시뮬레이션 
     - 명령어
       `curator --config /etc/td-agent/curator-config.yml --dry-run /etc/td-agent/manage_indices.yml`
     - 결과
       ![image](https://media.oss.navercorp.com/user/10347/files/27e27a86-0f5f-11e9-9746-8e306b6ad025)
   - 실제 실행
     - 명령어
       `curator --config /etc/td-agent/curator-config.yml /etc/td-agent/manage_indices.yml`
     - 결과
       ![image](https://media.oss.navercorp.com/user/10347/files/b8042100-0f5f-11e9-8f2e-17e2f6221106)

4. crontab 등록
   - curator-config.yml과 manage_indices.yml 권한 설정 필요 (755)
   `crontab -e`
   - 매 자정마다 manage_indices.yml 수행 
     - 동시에 많은 요청이 들어갈 경우 요청이 제대로 수행되지 않을 가능성이 있음
     - 새벽 시간대에 분산되도록 설정
   `0 0 * * * /usr/bin/curator --config /etc/td-agent/curator-config.yml /etc/td-agent/manage_indices.yml`
   ![image](https://media.oss.navercorp.com/user/10347/files/0f473420-0f60-11e9-803f-4f1adfea4115)

