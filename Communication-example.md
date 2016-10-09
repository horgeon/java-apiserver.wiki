# PHP

```php
<?php
header( 'Content-type: text/plain' );

$publicKey = 'yourPublicKey';
$privateKey = 'yourPrivateKey';
$method = 'POST';
$host = 'http://someurl';
$endpoint = '/someendpoint';
$query = array( 'foo' => 'bar' );

$queryhttp = http_build_query( $query );
$textToSign = $method . "\n" . $endpoint . "\n" . $queryhttp;
$signature = base64_encode( hash_hmac( 'sha256', $textToSign, $privateKey, true ) );
$url = $host . $endpoint . '?' . $queryhttp;
$headers = array(
	'API-PublicKey: ' . $publicKey,
	'API-Signature: ' . $signature
);

echo $url . "\n--\n" . $textToSign . "\n--\n";
print_r( $headers );
echo "\n--\n";

$curl = curl_init( $url );
curl_setopt( $curl, CURLOPT_CUSTOMREQUEST, $method );
curl_setopt(
	$curl,
	CURLOPT_HTTPHEADER,
	$headers
);
curl_exec( $curl );
curl_close( $curl );
?>
```