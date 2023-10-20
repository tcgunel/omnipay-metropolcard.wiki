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

/** @var \Omnipay\MetropolCard\Message\CreateCodeRequest $create_code_request */
$create_code_request = $gateway->createCode();

$create_code_request
    ->setMerchantCode("0000000000")
    ->setTerminalCode("0000000000")
    ->setAmount(1.99)
    ->setProductId(1)
    ->setTransactionReference(uniqid())
    ->setBearerToken($generate_token_response_data->data->token);

/** @var \Omnipay\MetropolCard\Message\CreateCodeResponse $create_code_response */
$create_code_response = $create_code_request->send();

/** @var \Omnipay\MetropolCard\Models\CreateCodeResponseModel $create_code_response_data */
$create_code_response_data = $create_code_response->getData();

var_dump($create_code_response_data);
```