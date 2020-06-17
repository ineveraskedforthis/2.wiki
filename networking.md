# messages from server
## 'new-message'
data of socket message:
`
{
    id: id of the message,
    msg: text of the message,
    user: name of sender
}
`
## 'users-online'

## 'market-data'
Example:
```js
{
  0: {
    amount: 1,
    id: 1626,
    market_id: 1626,
    owner_id: 1,
    owner_name: "123",
    owner_tag: "chara",  //type of owner
    price: 100,
    tag: "food",
    typ: "SELL"
  },
  1: {
    amount: 976,
    id: 22759,
    market_id: 1,
    owner_id: 1,
    owner_name: "random dudes",
    owner_tag: "pop",
    price: 100,
    tag: "meat",
    typ: "BUY"
  }
}
```

## 'char-info'

## 'log-message'

## 'battle-has-started'

## 'is-reg-completed'

## 'is-reg-valid'

## 'is-login-completed'

## 'is-login-valid'

## 'tags-tactic'

## 'skill-tree'

## 'tags'

## 'battle-update'

## 'battle-has-ended'

# messages to server
## 'buy'
```js
{
  tag: tag,  // what do you want to buy
  amount: amount, // how much do you want to buy
  money: money, // how much are you ready to spend?
  max_price: max_price // how much are you ready to spend on 1 item?
}
```
## 'sell'
```js
{
  tag: tag,  // what do you want to sell
  amount: amount, // how much do you want to sell
  price: max_price // how much do you want for 1 item?
}
```