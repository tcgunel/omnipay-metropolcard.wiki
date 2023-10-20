```php
/** @var \Omnipay\MetropolCard\Gateway $gateway */
$gateway = Omnipay::create('MetropolCard');

$gateway
    ->setConsumerId('000000')
    ->setConsumerName('CONSUMERNAME')
    ->setRefNo('00000')
    ->setAccessKey('ACCESSKEY')
    ->setAesPassword('X0X0X0X0X0X0')
    ->setTestMode(true);

/** @var \Omnipay\MetropolCard\Message\GenerateTokenRequest $generate_token_request */
$generate_token_request = $gateway->generateToken();

/** @var \Omnipay\MetropolCard\Message\GenerateTokenResponse $generate_token_response */
$generate_token_response = $generate_token_request->send();

/** @var \Omnipay\MetropolCard\Models\GenerateTokenResponseModel $generate_token_response_data */
$generate_token_response_data = $generate_token_response->getData();

var_dump($generate_token_response_data);

/** @var \Omnipay\MetropolCard\Message\QuerySaleInfoRequest $query_sale_info_request */
$query_sale_info_request = $gateway->querySaleInfo();

$query_sale_info_request
    ->setMerchantCode("0000000000")
    ->setTerminalCode("0000000000")
    ->setTransactionId(00000000)
    ->setBearerToken($generate_token_response_data->data->token);

/** @var \Omnipay\MetropolCard\Message\QuerySaleInfoResponse $query_sale_info_response */
$query_sale_info_response = $query_sale_info_request->send();

/** @var \Omnipay\MetropolCard\Models\QuerySaleInfoResponseModel $query_sale_info_response_data */
$query_sale_info_response_data = $query_sale_info_response->getData();

var_dump($query_sale_info_response_data);
```
