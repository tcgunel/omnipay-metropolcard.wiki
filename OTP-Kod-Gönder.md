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

/** @var \Omnipay\MetropolCard\Message\SendOtpRequest $send_otp_request */
$send_otp_request = $gateway->sendOtp();

$send_otp_request
    ->setMerchantCode("0000000000")
    ->setTerminalCode("0000000000")
    ->setUserRefNo("0000000000000000") // Kart no.
    ->setUserRefType(\Omnipay\MetropolCard\Constants\UserRefTypes::CARD_NO)
    ->setAmount(1.99)
    ->setBearerToken($generate_token_response_data->data->token);

/** @var \Omnipay\MetropolCard\Message\SendOtpResponse $send_otp_response */
$send_otp_response = $send_otp_request->send();

/** @var \Omnipay\MetropolCard\Models\SendOtpResponseModel $send_otp_response_data */
$send_otp_response_data = $send_otp_response->getData();

var_dump($send_otp_response_data);
```
