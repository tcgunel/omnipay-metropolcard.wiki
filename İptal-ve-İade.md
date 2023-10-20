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

/** @var \Omnipay\MetropolCard\Message\RefundRequest $refund_request */
$refund_request = $gateway->refund();

$refund_request
    ->setMerchantCode("0000000000")
    ->setTerminalCode("0000000000")
    ->setTransactionReference(uniqid())
    ->setTransactionId("00000000")
    ->setAmount(1.99)
    ->setRefundAmount(1.00)
    ->setBearerToken($generate_token_response_data->data->token);

/** @var \Omnipay\MetropolCard\Message\RefundResponse $refund_response */
$refund_response = $refund_request->send();

/** @var \Omnipay\MetropolCard\Models\RefundResponseModel $refund_response_data */
$refund_response_data = $refund_response->getData();

var_dump($refund_response_data);
```
