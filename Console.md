1. Работа с Докером:

sudo docker-compose ps
sudo docker-compose exec postgres'-1' psql -U wcdb
sudo docker-compose up -d; sudo docker-compose ps
docker exec postgres psql -U wcdb -d wcdb -c "SELECT ecp_id, webiomed_id FROM states where webiomed_id = 2538993" --csv > k1.
docker exec postgres psql -U wcdb -d wcdb -c "SELECT DISTINCT split_part(external_id, '.100.1.1.51:', 1) AS external_id_prefix, count(DISTINCT patient_id) FROM documents WHERE http_status < 300 AND is_document_sended = true Group by external_id_prefix;" --csv > tv.csv
docker exec postgres psql -U wcdb -d wcdb -c "SELECT p.ecp_id, p.webiomed_id FROM patients p WHERE NOT EXISTS (SELECT 1 FROM states s WHERE s.webiomed_id = p.webiomed_id AND s.ecp_id = p.ecp_id) AND p.webiomed_id > 0 " --csv > missing_complex.csv

2. SQL запросы в контейнер postgresql:
select count(id) from patients where patient_update_date between '2024-10-09' and '2024-10-10';

SELECT CAST(date_of_receipt AS DATE) AS Date, count(distinct patient_id) as pat, count(*) as docs
FROM documents
where date_of_receipt between '2024-10-31' and '2024-11-20'
and is_document_sended = true
GROUP BY CAST(date_of_receipt AS DATE);

select count(*) as docs, count(distinct patient_id) FROM documents where date_of_receipt between '2024-11-21' and '2024-11-22' and is_document_sended = true;

select count(*) as docs, count(distinct patient_id) FROM documents where is_document_sended = true;

Кол-во отправленных документов на платформу (ЕЦП)

select sum(cnt) from (select webiomed_id, microservice_name, max(docs_count) as cnt from webiomedrequests where http_status = 201 and microservice_name in ('json_docs', 'instrumental_research', 'medical_case', 'dn') group by webiomed_id, microservice_name);

SELECT
    count(distinct webiomed_id) FILTER (WHERE endpoint = '/patientid/api/v1/medical-data/patients/'AND http_status BETWEEN 200 AND 299) AS reg1,
    COUNT(DISTINCT webiomed_id) FILTER (WHERE endpoint = '/dhra/api/v3/webiomedmpi/requests/') AS upd,
    COUNT(CASE WHEN microservice_name = 'json_docs' AND http_status BETWEEN 200 AND 299 THEN 1 END) AS json_docs,
    COUNT(CASE WHEN microservice_name = 'dn' AND http_status BETWEEN 200 AND 299 THEN 1 END) AS dn_docs,
    COUNT(CASE WHEN microservice_name = 'medical_case' AND http_status BETWEEN 200 AND 299 THEN 1 END) AS medical_cases,
    COUNT(CASE WHEN microservice_name = 'instrumental_research' AND http_status BETWEEN 200 AND 299 THEN 1 END) AS instrumental_research,
    COUNT(CASE WHEN microservice_name = 'json_docs' AND http_status NOT BETWEEN 200 AND 299 THEN 1 END) AS json_docs_err,
    COUNT(CASE WHEN microservice_name = 'dn' AND http_status NOT BETWEEN 200 AND 299 THEN 1 END) AS dn_docs_err,
    COUNT(CASE WHEN microservice_name = 'medical_case' AND http_status NOT BETWEEN 200 AND 299 THEN 1 END) AS medical_cases_err,
    COUNT(CASE WHEN microservice_name = 'instrumental_research' AND http_status NOT BETWEEN 200 AND 299 THEN 1 END) AS instrumental_research_err,
    COUNT(CASE WHEN http_status BETWEEN 200 AND 299 THEN 1 END) AS requests_success,
    COUNT(CASE WHEN microservice_name IN ('medical_case', 'dn', 'json_docs', 'instrumental_research') AND http_status NOT BETWEEN 200 AND 299 THEN 1 END) AS requests_error,
    COUNT(*) AS sum_requests
FROM
    webiomedrequests
WHERE
    created_at > now() - interval '3 minutes';

select ecp_id, format('https://cloud.webiomed.ru/#/dataset/raw-data/%s', webiomed_id) from states where ecp_id in ();

INSERT INTO States (ecp_id, webiomed_id, signal_date, docs_date, cases_date, id, docs_state, signal_state, cases_state, instrumental_state) SELECT p.ecp_id,p.webiomed_id,'-infinity' AS signal_date, '-infinity' AS docs_date,  '-infinity' AS cases_date,  (select max(id) + 1 from patients) as id, 1 AS docs_state, 1 AS signal_state, 1 AS cases_state, 1 AS instrumental_state FROM Patients p WHERE p.ecp_id = ;


3. Остальные команды:

curl --location 'https://ecp38.is-mis.ru/api/user/login?login=&password='
curl -X GET 'https://ecp18.is-mis.ru/api/Webiomed/Person?sess_id=&Person_id='

$ sudo systemctl status cron && sudo systemctl enable --now cron.service || sudo systemctl enable --now crond.service; cd /opt/connect_cda/ && sudo docker-compose up -d; sudo docker-compose ps

python3 attach.py > logs.txt & disown

tail -f app.log 

python3 attach.py & disown

Удаление связей:
curl --location --request PUT 'https://ecp38.is-mis.ru/api/SetAttributeValuePerson/Webiomed?person_id=&sess_id=0pb4cssq9d9t427dq52hpugfip' \--header 'Cookie: PHPSESSID=paoqvh7v6h85e4068rvvgrjqkq' \--data ''
Просмотр связей:
curl --location 'https://ecp.yamalmed.ru/api/SetAttributeValuePerson/Webiomed?person_id=&sess_id='
Создание связей:
curl --location --request POST 'https://ecp38.is-mis.ru/api/SetAttributeValuePerson/Webiomed?person_id=&sess_id=&patient_id=48637046' \--header 'Cookie: PHPSESSID=paoqvh7v6h85e4068rvvgrjqkq' \--data ''

patient_id = webiomed_id


1. Зайти в директорию коннекта `$ cd /opt/connect_ecp_2.0`
1. Найти оба id `$ sudo docker-compose exec postgres psql -U wcdb`
1. Запрос `# select webiomed_id, ecp_id from patients where webiomed_id in ();`
1. Выйти Ctrl+D
1. Зайти в redis `$ sudo docker-compose exec redis redis-cli`
1. Добавить пациента в очередь `> lpush upd_queue "{\"ecp_id\": , \"webiomed_id\": , \"is_docs\": true, \"is_cases\": true, \"is_signal\": true}"`