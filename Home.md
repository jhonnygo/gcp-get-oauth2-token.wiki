# EXAMPLES

At this point, we assume that you have your token already generated.

The token looks like this

<pre>
{ access_token: 'ya29.c.b0Aaekm1oZDau6o_VVL1mMl1jg85qv8kmYIEpaRsAKeK4rcBm7aeWx03SqwBOwhX9W_Dabetr1o2W8awtkDlMIHKWy4t_213LbSq4TzLvsfq_PNLZGdNxh7AF6pUDApXiiqYNz3WbsAbdkUQ9rUQFnR7VCKRKEeeRnVv0CpCh23nQ6g3VyLLyA5o8LlomnLXff6gCoVFH2QwRFpAH348KYFVt1pys65mZ4aBYYbfBoJwJsJahlnSjSpFOhUBscqmlR2O5zX2h7aXFbxxQXbcRVapve3mymqvIk2_ebrB8IiSZrb5sjko-6tf4-JI6Iri8k6Qns_yxzOgUaRwep8xjoWruZZrwjSndv7RXk52-tZ5yxc3MaQz0JfRp31MIn2gsItr0hng4WFzs7RXutSZdi1WegvI7pJjZiq3dJitgQM9OcIYm2YwZ1e8hq-_9hFMasbw4pac84jfuwaswy8prhapspOpqVsV3yMWf_B9w7m-kgX1_dR3dWj7zXBcvjpuglZ65_m8B917l6m2ZBgaQa-FvsiVXqR-dQ_h3tFlWOSVVSY7FJyF5kfYMggJzV_OJJQIf4tzOar4ii62Wb8z_qOYp6_XS1_h4YxF5z0-cysi1lqanbJFQtseBjOhUBlaccugrjaxM8ccIprIehIbSz9-ww0BquScnfWmqB-lxO3Mx', expires_in: 3599, token_type: 'Bearer' }
</pre>

***

<br>

## GCS - GOOGLE CLOUD STORAGE

### :eight_spoked_asterisk: LIST BUCKETS - REQUEST - [ BY CURL ]

<pre>
curl --location 'https://storage.googleapis.com/storage/v1/b?project=***YOUR-PROJECT***' \
--header 'Authorization: Bearer ya29.c.b0Aaekm1oZDau6o_VVL1mMl1jg85qv8kmYIEpaRsAKeK4rcBm7aeWx03SqwBOwhX9W_Dabetr1o2W8awtkDlMIHKWy4t_213LbSq4TzLvsfq_PNLZGdNxh7AF6pUDApXiiqYNz3WbsAbdkUQ9rUQFnR7VCKRKEeeRnVv0CpCh23nQ6g3VyLLyA5o8LlomnLXff6gCoVFH2QwRFpAH348KYFVt1pys65mZ4aBYYbfBoJwJsJahlnSjSpFOhUBscqmlR2O5zX2h7aXFbxxQXbcRVapve3mymqvIk2_ebrB8IiSZrb5sjko-6tf4-JI6Iri8k6Qns_yxzOgUaRwep8xjoWruZZrwjSndv7RXk52-tZ5yxc3MaQz0JfRp31MIn2gsItr0hng4WFzs7RXutSZdi1WegvI7pJjZiq3dJitgQM9OcIYm2YwZ1e8hq-_9hFMasbw4pac84jfuwaswy8prhapspOpqVsV3yMWf_B9w7m-kgX1_dR3dWj7zXBcvjpuglZ65_m8B917l6m2ZBgaQa-FvsiVXqR-dQ_h3tFlWOSVVSY7FJyF5kfYMggJzV_OJJQIf4tzOar4ii62Wb8z_qOYp6_XS1_h4YxF5z0-cysi1lqanbJFQtseBjOhUBlaccugrjaxM8ccIprIehIbSz9-ww0BquScnfWmqB-lxO3Mx'
</pre>

<br>

## GCE - GOOGLE COMPUTE ENGINE

### :eight_spoked_asterisk: GET INSTANCES - REQUEST - [ BY CURL ]

<pre>
curl --location 'https://compute.googleapis.com/compute/v1/projects/***YOUR-PROJECT***/zones/***YOUR-ZONE***/instances' \
--header 'Authorization: Bearer ya29.c.b0Aaekm1oZDau6o_VVL1mMl1jg85qv8kmYIEpaRsAKeK4rcBm7aeWx03SqwBOwhX9W_Dabetr1o2W8awtkDlMIHKWy4t_213LbSq4TzLvsfq_PNLZGdNxh7AF6pUDApXiiqYNz3WbsAbdkUQ9rUQFnR7VCKRKEeeRnVv0CpCh23nQ6g3VyLLyA5o8LlomnLXff6gCoVFH2QwRFpAH348KYFVt1pys65mZ4aBYYbfBoJwJsJahlnSjSpFOhUBscqmlR2O5zX2h7aXFbxxQXbcRVapve3mymqvIk2_ebrB8IiSZrb5sjko-6tf4-JI6Iri8k6Qns_yxzOgUaRwep8xjoWruZZrwjSndv7RXk52-tZ5yxc3MaQz0JfRp31MIn2gsItr0hng4WFzs7RXutSZdi1WegvI7pJjZiq3dJitgQM9OcIYm2YwZ1e8hq-_9hFMasbw4pac84jfuwaswy8prhapspOpqVsV3yMWf_B9w7m-kgX1_dR3dWj7zXBcvjpuglZ65_m8B917l6m2ZBgaQa-FvsiVXqR-dQ_h3tFlWOSVVSY7FJyF5kfYMggJzV_OJJQIf4tzOar4ii62Wb8z_qOYp6_XS1_h4YxF5z0-cysi1lqanbJFQtseBjOhUBlaccugrjaxM8ccIprIehIbSz9-ww0BquScnfWmqB-lxO3Mx'\'', expires_in: 3599, token_type: '\''Bearer'
</pre>

<br>

## MORE INFORMATION ABOUT REQUESTS

* :arrow_forward: **[API EXPLORER](https://developers.google.com/apis-explorer?hl=es-419)**
* :arrow_forward: **[GCE](https://cloud.google.com/compute/docs/reference/rest/v1)**
* :arrow_forward: **[GCS](https://cloud.google.com/storage/docs/json_api/v1/)**  
