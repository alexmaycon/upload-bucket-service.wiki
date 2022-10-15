As of v0.0.3-alpha, you can configure a webhook in `application.properties`, to receive a notification with the status and details of the job execution.

In this example, we configure an endpoint in ORDS (Oracle Rest Data Services) that will be our hook.

First, your API endpoint needs to be configured for the POST method and can receive either JSON or XML in the body.

Sample ORDS RESTful Service:

![](https://lh3.googleusercontent.com/9M3Hhg84RW6c3UAQBOUeYnzRftFbI6YSazlUIC84JBT5ixaPVnioUEBSydgXgSLa6uBWKsx7RxAKe06qlING8z-UN-29xsAe_2gLWvoOQ9AKn2P48CvNsYv90FOxifwA74OlgiWVJDozVpmANYb9hHq5YA0d6QDAgMCBbKRVqmuiHTeoFdjZuRuM9bHxcBhJCJuiYSSpBPgTmKRNCEDvuQIQHO4so-99QjPu8kkkNJ6UBv5CjMUHV9iQghjMsTPVgZuIxUTF0WAwubpK6GaedOq1_oLwYKVyRb4AEadb7EmOiwfM4udXp3jbE08SqCWjmn5cFXsj9WXuN9nl3qbOfNQbX9IV9cZOKFcNJzdXXRjZ0cSp_j-HbUb8kUfP4qj9PEeLosmgKToJwNf5FxYA5KlOFPG_Yo5mgUXeoDyCjyXY-bhQjUMb7VJVXrs3i0PTJJ5qBhCUv3kSYTr4wckAMrx_i8p5joYR2hZgTbzIJxPET9L2H32bLXGHa_ntWLDobbIk1AGR4g_VpX6CmjQY821bUc8tJUx8gxRqIkQiFtAwnacsV4aSjK2rQQKyAykK9nFQrnAdBlEkBkcZos7EiJ6CWGW18U_2QpYu8TSSb1GlZpI5CXMMwdJA7kLbDIz9eY5ovFFzOOYM-_LcLr5orOuH1d65CYZnArVWlyvAa_wc3pkZfeEPsxryXTeD7T3ay_iBp7nPjAosRTW9EapYJ8hDtQJ8CbGnQkiPRj0Y1lQuQ-jhnHr4D-y_YRZimV2CMWdJPsUX3TcWzTC_YL41yBNfokY0Qa_ejrMg6eX9-HaTdxRtfaP6A5FBdmLGXZR-JCb92dA8PSx8a4cP2MlM8Je7lIKT7nVdKC0iZHwrWBv0IlkZZsTcd6It8wVAHz09PTrU0JWYe66Z7lNAWs0iAVNcHCQvfbbxRCMEWw=w1183-h711-no?authuser=0)

```sql
BEGIN
  ORDS.DEFINE_MODULE(
      p_module_name    => 'cloud',
      p_base_path      => '/cloud/',
      p_items_per_page => 25,
      p_status         => 'PUBLISHED',
      p_comments       => NULL);

  ORDS.DEFINE_TEMPLATE(
      p_module_name    => 'cloud',
      p_pattern        => 'upload-bucket-service',
      p_priority       => 0,
      p_etag_type      => 'HASH',
      p_etag_query     => NULL,
      p_comments       => NULL);

  ORDS.DEFINE_HANDLER(
      p_module_name    => 'cloud',
      p_pattern        => 'upload-bucket-service',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_mimes_allowed  => 'application/json',
      p_comments       => NULL,
      p_source         => 
'BEGIN

    INSERT INTO OCI_BUCKET_HOOK (BODY) VALUES (:body);

    COMMIT;

END;');

    
        
COMMIT;

END;
```

The table script can be consulted below:

```sql
CREATE TABLE OCI_BUCKET_HOOK
(
  ID         RAW(32)                            DEFAULT ON NULL SYS_GUID()    NOT NULL,
  BODY       CLOB                               NOT NULL,
  DT_RECORD  TIMESTAMP(6)                       DEFAULT ON NULL CURRENT_TIMESTAMP NOT NULL
);

ALTER TABLE OCI_BUCKET_HOOK ADD CONSTRAINT PK_OCI_BUCKET_HOOK PRIMARY KEY (ID);

ALTER TABLE OCI_BUCKET_HOOK ADD (
  CONSTRAINT OCI_BUCKET_HOOK_JSON
  CHECK (BODY IS JSON)
  ENABLE VALIDATE);
```

We configure the URL in our `application.properties` file:

```properties
# Run every 30 minutes
service.cron=0 0/30 * * * ?
# Web hook URL
service.hook=http://localhost:8080/ords/teste/cloud/upload-bucket-service
# Content-type: could be application/xml or application/json
service.hookContentType=application/json
# Bucket name
service.oci.bucket=teste
# Folder that will be loaded
service.folders[0].directory=C:/temp
```

Result using `application/json`:

![image](https://user-images.githubusercontent.com/5413997/196007116-559ae1f7-cc6d-4b70-95c2-c1415ad8487f.png)

Result using `application/xml`:

![](https://lh3.googleusercontent.com/IvcLAqzl1w-fpoArGtB7py88hzGIffVcYm64iDDn37pATQUN0nz70sCbxkbo89AYJbpT4Gxjw3toe7uv2_Oll7H68h_nsIjnLoMwq2Sgmr_b5gxb2GI-z-PdhxUhUyhcAI2vMHnG_Eo6sD5P_PgOjFlvXfoj1XiiUrFI8efFd7QLeinwU_rVCBsZGqJOFRFfzxxcWX6cmCd2JS65oSZiFQme_K3YeuW8dPpc_bi5bMbN_r6qBw04DMsy6n_HaBCrhRe73vwHuwqBv1jZc-Mbjblghpzj5AaBrT6lxm0r6NzuCWm7gMo8MHVPzfU4cS6Zw8SRJtYPLV4v6feBsPOmmSCZ1kh_n2WEeHF7hOj3oHFsTDkN_h1ulhWJxhFtNzeq32lzsot3j8uK4BrUtG9HvcAHSMVim-H255d6NIpBya19dRiwkVaipq6t6L_SyzUJuOTVKHiCF1br0vVyOEPL67G96nJCej0FekMk3g11e92RtDNQdJk3cIg1Ba0QaXf4taWdlC2-iCW_C5Q4kh-R9w9zTt0wQCDWhfcCyEYa_EreK32f3GDg6Fxg86V1dSbQPp5NkNP_TFMjX8UOiPjzWRobBVKmTIQSQyVQmqhp-GCm6xUWsO9kU942gf3wtbqyujlBqQHjawiZyFGzr4axFJvfl0LHjSBQBLGvNACg3EHYqADPWZSfg7fIvTVQUUl4zaIcJ8-Sig4H7--qjGXjFs-zdhEpj3KlGIyk6pfr6VazUeQzSqJ9FfZmFdjZmTUMjWbK6fCokJ9S0-fKHdJ-AaO3UDRaa7g61VcIK_BVV9_07ln1z8Ca7zDWEAIl4oH29w2NAo_rhb-6Ra_yquePWCrsoChqnC1Fpm__bV5JdoP14uQNOGtZ6O369XIDF-K2yk8PJOfnbeFDLCJ9K3xxkwpCsmiUsTenxSRc4Q=w1358-h266-no?authuser=0)

![](https://lh3.googleusercontent.com/pcEE0E_mk369moa0PjG2noWA-Uzo5qZg6rAj6jdj0hysO3chFUnFQR0-Ka4ZeMjV2Z9v06H0Qz476OYVVuBz3H5Bfc-WbSff31-B0J_WuKjWd8A1bBDgCoD1doxHjX1WRk1o3KW0I9S8oxNNSw5_BT8B4wD_qz0kGL51Xpuw47FMt6mHJ8kMosZf8jWOFYq1p86brcIAbLzgwRwa1y7n-VcZb9RSBdnHFnXhlu3aZuXzG12W-_1RGQf7b9nk-nGLqzSFOnJwFBj09OPnmIcK_Ws6Hx0ukXx6R0c-Ui1EBaJnnZQVW9kZduAY7g79KeT8yqPEgGyNZDk0ElcR5jMMqa70zJR0uN4l9o-q4dHvfHFT1e3xyyJYbqaYKaymCHmqoo2nSJUIFfPV7Vseiqpl0kb2XK84lFgrszv28z26-xk_UFOHVWNZHATztUV9NJ7Ge6ygtuD13jH07KHeOvOm-g6aao5a5uqSgqrIGUfg22IvsPS9kJSuGivHdE_nQjqgNTBfF7Rpd5_kc7vf6QslkLebS3HQxpN9tPi3-8zUQ6UEZ_LY8LDEVpiiak34wxxMh6gyR2w3C7keBRfhfkJiFnzICXwB0JNQkO_KdIP58XZUBVwaDWfjt5utIQbyH9pJPqa2dYFTBQeQM-wwhH79kdi4D5fiaJ-lgId9QqDvfK6AwE9dYMeLTGM_NNzcXQbGkAWDbrnhO4ht0vwWm_7ezdlzEVejCp16k7rFXSdcOd0PlFrEloSO93OeLulUJgcLowLjpxhwjjXUIsshQqBSiPrWeOFfv6p6ihjIX5alhT534WCWZObOZry1gUMAAAh_D4_LXYN5zuilI-Wo0ykBF3LeD6mMH7UL0Ci4oIArYMucPcGEx3F_7kUMEhG35fSZEbnEyHTtVnuMwUqDT00KT6R1krMqD4Wlfwsbyw=w1038-h610-no?authuser=0)

![Toad_1aTyaMbB82](https://user-images.githubusercontent.com/5413997/195706425-d9922e4c-9c7e-4ef4-aa51-c43c24f178c1.png)

You can create a report in Oracle APEX with the following SQL query:

![](https://lh3.googleusercontent.com/57-giNEubGtjrwapF-R0HiaeVpfQy8hSDR0-NDkrTeimD_9bxW-EtUhM9-PcG4bK682Wxj_irit26CZY3P2EnhhGvuWPpnnBZNIi2ba8f5Z9W33zatwTpMgDJMuZ6AH4_OdwJ_XASLpb-PpfYan1Qv25qi4HzuZ_n7QYo8PdN2AQgSK5M-0Rx3qcGAtDMqZs6pVCvzOYlxAuGnvofaGHoccxQxAGm9fZQ3vyyaDEryrnR9cpKwgU7fsfgpYhxDaY2H5QKAtLoaeyQBqKsmQJZdcNeeTn9OROF2X7d5tMLDG6zRnfkv75cs2Ldvce2R6rAD9fDK-HCGfxNmUSr5knKGhyLCIN3ReF6DfUnCjeTztA_NePIbXpK_Vixop0KjF6sf8_Ry8mwfgZRSjCSThVEJTnF1lGL64PkOVq5PbqMhqRHI-0_v4mCw0lAhhPSAvm2i51D-RrPlnW-sDR8PwGXo45c3rjmqe2EM9HGjMQ9F4ecOgYb9cqqHZHE0FKwwfelvRSnkoYp_P9lCBJRdEmxSt6pak0lkmAs3DlqWZX6FFgDxrql6LcgTavUin9asEldRFNjGiP3o0597TJ_q4dxWIcJDnVOG7qZ-wklDVTMIMAeBO0mzA_C22nfFiuLFnI_5Oh45y4kx-SOD74509wTh0gNbUeT2w4a9ui0MtIP3P4TtJnm6bt5y31F6qy8N7po6WD6r6sLMLaG0KFUFpp44TbcB_yBcju0ufbHbyBrqe6YySXMpdoBg_3KQ3wYPRO2y9IzpEBU8qcYN7BmOxVrGcjPT1TMCKOQiBgNV8Mzxf5Xlh2jV4fh_40wIcTlE0R4ZNxH5_IF7BtMjMevgACcMsXGbQac20-V-WY0Pxlq4VSYQsb7MSTZqUvWHveKBriJH8k_9sxeGO7FOH0vKDacVOtweHtykCg3jClqw=w1120-h48-no?authuser=0)

Json:

```sql
  SELECT js.job_name,
         js.job_status,
         js.job_details,
         TO_TIMESTAMP_TZ (js.created_time, 'RRRR-MM-DD"T"HH24:MI:SSTZHTZM') AT TIME ZONE '-03:00' createdTime,
         TO_TIMESTAMP_TZ (js.end_time, 'RRRR-MM-DD"T"HH24:MI:SSTZHTZM') AT TIME ZONE '-03:00' endTime,
         LISTAGG (js.MESSAGE, ';') messages
    FROM OCI_BUCKET_HOOK oci,
         JSON_TABLE (
                     oci.body,
                     '$'
                     COLUMNS (
                              job_name VARCHAR2 (4000) PATH '$.jobName',
                              job_status VARCHAR2 (4000) PATH '$.jobStatus',
                              job_details VARCHAR2 (4000) PATH '$.details',
                              created_time VARCHAR2 (4000) PATH '$.createdTime',
                              end_time VARCHAR2 (4000) PATH '$.endTime',
                              NESTED PATH '$.exceptions[*]' COLUMNS (MESSAGE VARCHAR2 (4000) PATH '$.message')
                             )
                    ) AS js
GROUP BY js.job_name,
         js.job_status,
         js.job_details,
         TO_TIMESTAMP_TZ (js.created_time, 'RRRR-MM-DD"T"HH24:MI:SSTZHTZM') AT TIME ZONE '-03:00',
         TO_TIMESTAMP_TZ (js.end_time, 'RRRR-MM-DD"T"HH24:MI:SSTZHTZM') AT TIME ZONE '-03:00'
ORDER BY TO_TIMESTAMP_TZ (js.created_time, 'RRRR-MM-DD"T"HH24:MI:SSTZHTZM') AT TIME ZONE '-03:00'
```

XML:

```sql
WITH DATA AS (SELECT OCI_BUCKET_HOOK.*, XMLTYPE (OCI_BUCKET_HOOK.body) XML_BODY FROM OCI_BUCKET_HOOK)
SELECT EXTRACTVALUE (DATA.XML_BODY, '/hook/jobName') job_name,
       EXTRACTVALUE (DATA.XML_BODY, '/hook/jobStatus') job_status,
       EXTRACTVALUE (DATA.XML_BODY, '/hook/details') details,
       EXTRACTVALUE (DATA.XML_BODY, '/hook/createdTime') created_time,
       EXTRACTVALUE (DATA.XML_BODY, '/hook/endTime') end_time
  FROM DATA;
```

Oracle Apex report:

[](https://lh3.googleusercontent.com/pw/AL9nZEXP_6rushIpN5h3a1TgfnPcznjwItmGneLt7kdjaij01nTeWLu7WJg0fI-yJLuEz-Nl3SBFolOjAyD26NcdRgw6unN8HQQ6JSemT9Vr1Pj_Y8WPm1XMb0PgE54cvyFOTzGB_JAMGw8o7MpQaukMpOEo=w1358-h266-no?authuser=0)

![image](https://user-images.githubusercontent.com/5413997/195699067-493ed694-10c9-48d7-80ab-46f774c89320.png)
