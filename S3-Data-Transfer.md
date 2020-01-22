파일 복사
aws s3 cp vs aws s3 sync
cp와 sync의 차이는 cp로 복사할 경우 단일 파일복사를 할 때 주로 사용하며, 다중 파일을 복사할 경우 --recursive 옵션 사용해야한다.
sync의 경우 단일, 다중 파일 옵션없이 가능하며 수정된 파일까지도 동기화 시켜줍니다.

##### ec2 to s3
<pre><code>aws s3 sync {path} {s3 path}
aws s3 sync {s3 path} {ec2 path}

ex) aws s3 sync /app/erp/erp/upload/photo/ s3://erp-dev-data-bucket/student-pic
</code></pre>

##### s3 to s3
<pre><code>aws s3 sync {s3 path} {s3 path}

ex) aws s3 sync s3://erp-dev-data-bucket s3://ams-prod-data-bucket
</code></pre>

##### s3 bucket 조회
<pre><code>aws s3 ls s3://erp-dev-data-bucket        // 버킷의 객체 조회 -- 보통 디렉토리(폴더)라고 표현하지만 aws에서는 객체라는 표현을 사용함
aws s3 ls s3://erp-dev-data-bucket/객체경로    // 객체 파일 조회
</code></pre>