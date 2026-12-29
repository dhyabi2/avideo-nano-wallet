# AVideo Nano (XNO) wallet top-ups

A payment method for the [AVideo](https://github.com/WWBN/AVideo) YPTWallet plugin: users add funds to their wallet by
sending Nano (XNO) straight to the site's own Nano account.

- No payment processor, no API key and no wallet key on the server. The plugin only reads the ledger through a Nano
  node's RPC (default `https://rainstorm.city/api`; your own node works too).
- Nano transfers have no memo, so every top-up asks for its own exact amount: the price in XNO rounded up to 0.001,
  plus a tag of 0.000001 to 0.000999 XNO that no other quote of the last week uses. Amounts are chosen under a MySQL
  named lock, so two checkouts never get the same one.
- The checkout shows a QR code and a `nano:` link, plus the amount and the account to copy by hand.
- A top-up is credited once a confirmed send of exactly that amount to the site's account is found, once per send block
  (`YPTWallet::processPaymentOnce`). A payment made after the page stopped showing the quote is still matched for a
  week.
- Optional margin (`NanoMarginPercent`, default 0): a percentage added to the XNO amount, for conversion fees and small
  price moves. The wallet credit stays the same.
- Exchange rate: the free [fawazahmed0 currency-api](https://github.com/fawazahmed0/exchange-api) (two mirrors), in the
  wallet's own currency.

## Install

1. Copy the `YPTWalletNano` folder into your AVideo installation as `plugin/YPTWallet/plugins/YPTWalletNano`.
2. In the admin plugin settings for **YPTWallet**, tick `enablePlugin_YPTWalletNano` and fill in:
   - `NanoReceivingAccount`: your `nano_` address (it is checked with the node's `validate_account_number`);
   - `NanoRPCURL`: a Nano node RPC URL;
   - `NanoQuoteMinutes`: how long the checkout page shows a quote (default 30);
   - `NanoMarginPercent`: optional margin, 0 to 100 (default 0).
3. "Nano (XNO)" now appears on the Add Funds page.

Pocket incoming payments in your wallet from time to time: the plugin reads both receivable and received blocks, and
stops with an error rather than guessing if more than 1000 are waiting.

## Files

| File | Role |
|---|---|
| `YPTWalletNano.php` | settings, quotes, payment matching, crediting |
| `confirmButton.php` | the button on the Add Funds page |
| `requestPayment.json.php` | creates a quote and returns the checkout URL |
| `checkout.php` | the payment page (QR, amount, account, live status) |
| `status.json.php` | the page's status poll; checks the node and credits once |

## License

MIT, see [LICENSE](LICENSE).
