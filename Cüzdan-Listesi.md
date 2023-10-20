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

/** @var \Omnipay\MetropolCard\Message\UsableWalletListRequest $usable_wallet_list_request */
$usable_wallet_list_request = $gateway->usableWalletList();

$usable_wallet_list_request
    ->setMerchantCode("0000000000")
    ->setBearerToken($generate_token_response_data->data->token);

/** @var \Omnipay\MetropolCard\Message\UsableWalletListResponse $usable_wallet_list_response */
$usable_wallet_list_response = $usable_wallet_list_request->send();

/** @var \Omnipay\MetropolCard\Models\UsableWalletListResponseModel $usable_wallet_list_response_data */
$usable_wallet_list_response_data = $usable_wallet_list_response->getData();

var_dump($usable_wallet_list_response_data);
```
