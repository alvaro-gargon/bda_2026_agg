::: {.cell .code execution_count="1"}
``` {.python}
pip install boto3
```

::: {.output .stream .stdout}
    Requirement already satisfied: boto3 in /opt/conda/lib/python3.11/site-packages (1.43.127)
    Requirement already satisfied: botocore<1.44.0,>=1.43.127 in /opt/conda/lib/python3.11/site-packages (from boto3) (1.43.127)
    Requirement already satisfied: jmespath<2.0.0,>=0.7.1 in /opt/conda/lib/python3.11/site-packages (from boto3) (1.1.0)
    Requirement already satisfied: s3transfer<0.20.0,>=0.19.0 in /opt/conda/lib/python3.11/site-packages (from boto3) (0.19.3)
    Requirement already satisfied: python-dateutil<3.0.0,>=2.1 in /opt/conda/lib/python3.11/site-packages (from botocore<1.44.0,>=1.43.127->boto3) (2.8.2)
    Requirement already satisfied: urllib3!=2.2.0,<3,>=1.25.4 in /opt/conda/lib/python3.11/site-packages (from botocore<1.44.0,>=1.43.127->boto3) (2.0.7)
    Requirement already satisfied: six>=1.5 in /opt/conda/lib/python3.11/site-packages (from python-dateutil<3.0.0,>=2.1->botocore<1.44.0,>=1.43.127->boto3) (1.16.0)
    Note: you may need to restart the kernel to use updated packages.
:::
:::

::: {.cell .code execution_count="2"}
``` {.python}
import boto3
try:
    s3=boto3.client('s3')
except Exception as e:
    print("ERROR:",e)
```
:::

::: {.cell .code execution_count="3"}
``` {.python}
#Creacion del bucket
s3.create_bucket(Bucket='datalake-turismo-bronce-agg')
```

::: {.output .execute_result execution_count="3"}
    {'ResponseMetadata': {'RequestId': 'VR963J5G8HQGQ0T7',
      'HostId': 'VAHjS1IYnXnDakr55vhRMOh60UNDKeMszzq4yRhkuLpHmOztKrnhxsv1IzBB7SsfcVpQLTc/r50=',
      'HTTPStatusCode': 200,
      'HTTPHeaders': {'x-amz-id-2': 'VAHjS1IYnXnDakr55vhRMOh60UNDKeMszzq4yRhkuLpHmOztKrnhxsv1IzBB7SsfcVpQLTc/r50=',
       'x-amz-request-id': 'VR963J5G8HQGQ0T7',
       'server': 'AmazonS3',
       'date': 'Wed, 18 Nov 2026 11:13:44 GMT',
       'location': '/datalake-turismo-bronce-agg',
       'x-amz-bucket-arn': 'arn:aws:s3:::datalake-turismo-bronce-agg',
       'content-length': '0'},
      'RetryAttempts': 0},
     'Location': '/datalake-turismo-bronce-agg',
     'BucketArn': 'arn:aws:s3:::datalake-turismo-bronce-agg'}
:::
:::

::: {.cell .code execution_count="4"}
``` {.python}
s3.upload_file('playas.csv', 'datalake-turismo-bronce-agg', 'bronce/catalogos/miteco_playas/v1/playas.csv')
s3.upload_file('Playas_codigos.csv', 'datalake-turismo-bronce-agg', 'bronce/catalogos/aemet_codigos/v1/playas_codigos.csv')
```
:::

::: {.cell .code execution_count="5"}
``` {.python}
import requests
import json
primer_salto=requests.get(
    "https://opendata.aemet.es/opendata/api/prediccion/especifica/playa/0406614",
    headers={
      "api_key": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhbHZhcm8uZ2FyY2lhLmRhd0BnbWFpbC5jb20iLCJqdGkiOiI3Y2NiN2UyZi04ZWUxLTRhZjAtYTU2My0wYzE4MDIwMjljYmIiLCJleHAiOjE4MDMwMjg2MzQsImlzcyI6IkFFTUVUIiwiaWF0IjoxNzk0Mzg4NjM0LCJ1c2VySWQiOiI3Y2NiN2UyZi04ZWUxLTRhZjAtYTU2My0wYzE4MDIwMjljYmIiLCJyb2xlIjoiIn0.-X44oTxTpKFXFsg0l2qkR-J9bPQKFir-LxFS8OXDw_o"
    }
)
primer_salto_datos=primer_salto.json()
segundo_salto=primer_salto_datos["datos"]
datos=requests.get(segundo_salto)
datos.encoding = "ISO-8859-15"
datos_prediccion=datos.json()
with open("./0406614.json", "w", encoding="utf-8") as f:
        json.dump(datos_prediccion, f, ensure_ascii=False, indent=2)
```
:::

::: {.cell .markdown}
Recoge los datos con tildes correctamente
:::

::: {.cell .code execution_count="6"}
``` {.python}
from datetime import datetime, timezone
ahora = datetime.now(timezone.utc)
timestamp_iso = ahora.strftime("%Y-%m-%dT%H:%M:%SZ")
s3.upload_file('0406614.json','datalake-turismo-bronce-agg','bronce/meteorologia/aemet_prediccion_playas/year=2026/month=11/day=17/pred_playa_0406614_08:51:20',ExtraArgs={"Metadata": {"source": "MITECO_OpenData", "ingestion_timestamp": timestamp_iso}})
s3.put_object(Bucket='datalake-turismo-bronce-agg', Key='0406614_en_memoria.json', Body=segundo_salto, Metadata={"source": "AEMET_API", "ingestion_timestamp": timestamp_iso})
```

::: {.output .execute_result execution_count="6"}
    {'ResponseMetadata': {'RequestId': 'W6K2BK20EP5N18B8',
      'HostId': 'UegYP5C+nmR2r1yqk4PJ4uu23ZWeZJ2BWhfvAxNmtZFtoslNKDHqV02YaQoAoTBZ27Ar25/iAaw=',
      'HTTPStatusCode': 200,
      'HTTPHeaders': {'x-amz-id-2': 'UegYP5C+nmR2r1yqk4PJ4uu23ZWeZJ2BWhfvAxNmtZFtoslNKDHqV02YaQoAoTBZ27Ar25/iAaw=',
       'x-amz-request-id': 'W6K2BK20EP5N18B8',
       'server': 'AmazonS3',
       'date': 'Wed, 18 Nov 2026 11:13:46 GMT',
       'x-amz-server-side-encryption': 'AES256',
       'etag': '"d8b54045392c65b1c177606c28715006"',
       'x-amz-checksum-crc32': '7nptTw==',
       'x-amz-checksum-type': 'FULL_OBJECT',
       'content-length': '0'},
      'RetryAttempts': 0},
     'ETag': '"d8b54045392c65b1c177606c28715006"',
     'ChecksumCRC32': '7nptTw==',
     'ChecksumType': 'FULL_OBJECT',
     'ServerSideEncryption': 'AES256'}
:::
:::

::: {.cell .code}
``` {.python}
```
:::
