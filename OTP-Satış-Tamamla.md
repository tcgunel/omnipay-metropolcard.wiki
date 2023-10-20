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

/** @var \Omnipay\MetropolCard\Message\SaleWithOtpRequest $sale_with_otp_request */
$sale_with_otp_request = $gateway->saleWithOtp();

$sale_with_otp_request
    ->setMerchantCode("0000000000")
    ->setTerminalCode("0000000000")
    ->setUserRefNo("0000000000000000")
    ->setUserRefType(\Omnipay\MetropolCard\Constants\UserRefTypes::CARD_NO)
    ->setProductId(1)
    ->setWalletId(1)
    ->setAmount(1.99)
    ->setTransactionReference(uniqid())
    ->setOtpRefCode('81d783e6-2387-4c15-9b6e-822f904f133b') // sendOtp()'den alınan ref kod.
    ->setOtp('000000')
    ->setBearerToken($generate_token_response_data->data->token);

/** @var \Omnipay\MetropolCard\Message\SaleWithOtpResponse $sale_with_otp_response */
$sale_with_otp_response = $sale_with_otp_request->send();

/** @var \Omnipay\MetropolCard\Models\SaleWithOtpResponseModel $sale_with_otp_response_data */
$sale_with_otp_response_data = $sale_with_otp_response->getData();

var_dump($sale_with_otp_response_data);
```
