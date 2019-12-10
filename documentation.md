# database tables

|table|columns|
|---|---|
|accounts|login, password_hash, id, char_id|         
|chars|id, user_id, cell_id, name, hp, max_hp, savings, stash, equip, data|       
|last_id|id_type, last_id|  
|battles|id, ids, teams, positions|  
|cells|id, x, y, name, market_id, owner_id, pop_id|  
|markets|id, data|  
|market_orders|id, typ, tag, owner_id, amount, price, market_id|  
|agents|id, cell_id, name, savings, stash|  
|consumers|id, cell_id, name, savings, stash, data|  
|pops|id, cell_id, name, savings, stash, data, race_tag, ai_tag|  
|enterprises|id, cell_id, name, savings, stash, data, ai_tag|  

# Classes
## State
## StateMachine
## Savings
## Stash
## MarketOrder
## Market
|tag|method|description|
|---|---|---|
|_async_| init(pool, world, cell_id, owner)|...|
|_async_| update(pool)||
|_async_| set_taxes(pool, tag, x)||
|_async_| buy(pool, tag, buyer, amount, money, max_price = null)||
|_async_| sell(pool, tag, seller, amount, price)||
|_async_| new_order(pool, typ, tag, amount, price, agent)||
|_async_| execute_buy_order(pool, order, amount, seller)||
|_async_| execute_sell_order(pool, order, amount, buyer)||
|_async_| clear_empty_sell_orders(pool, tag)||
|_async_| clear_empty_buy_orders(pool, tag)||
|_async_| clear_agent_orders(pool, agent, tag, save = true)||
|_async_| clear_agent_sell_orders(pool, agent, tag)||
|_async_| clear_agent_buy_orders(pool, agent, tag)||
|_async_| get_money_on_hold(pool, agent)||
|_async_| cancel_buy_order(pool, order_id)||
|_async_| cancel_sell_order(pool, order_id)||
||check_cost(list_of_goods)||
||guess_cost(list_of_goods)||
||check_tag_cost(tag, amount) ||
||guess_tag_cost(tag, amount)||
||get_total_cost_of_placed_goods_with_price_less_or_equal(tag, x)||
||get_average_tag_price(pool, tag)||
||find_amount_of_goods_for_buying(max_amount, money, goods)||
||get_most_profitable_building(pool) ||
||get_orders_list() ||
|_async_| save_to_db(pool) ||
|_async_| load_to_db(pool)||
||get_json()||
## Cell
## Map
## World
## Battle
### attributes
|attribute|description|
|---|---|
|id|id|
|range|starting distance between enemies|
|world|to get access to world methods|
|ids|ids of participants|
|positions|positions of participants|
|stash|final reward for a winner|
|savings|final money reward for a winner|
### methods
|tag|method|description|
|---|---|---|
|_async_|update(pool)||
|_async_|action(pool, actor_index, action)|make decided move|
||is_over()|check if battle is over|
|_async_|collect_loot(pool)|collect loot from dead characters to distribute it later|
||reward()|calculate total exp reward|
|_async_|reward_team(pool, team, exp)||
|_async_|load_to_db(pool)||
|_async_|save_to_db(pool)||
|_async_|delete_from_db(pool)||
|_async_|transfer(pool, target, tag, x)|stash manipulation|
## Agent
## Consumer
## Pop
## Profession
## ProfessionGraph
## Enterprise
## Character
### stats
|tag|description|
|---|---|
|musculature|increase attack damage, speed|
|breathing|provide ability to engage in longer fights |
|coordination|increase your ability to do acrobatic stuff, become better with various martial arts and weapons|
|vis|vision|
|int|intelligence - ability to learn more complex things|
|tac|tactics - more tactic slots|
|mem|memory - ability to learn new things|
|pow|power - power of your magic|
|tou|toughness - dealing with stress|

### tactic slot structure
`
{
  trigger: 
  {
    target: 'me'
    tag: 'hp',
    sign: '>',
    value: '0'
  },
  action:
  {
    target: 'me',
    action: 'kill'
  }
}
`
#### possible values
|what|what|
|---|---|
|target|me, closest_enemy|
|tag|hp, blood, rage|
|sign|> >= < <= ==|
|value|integer numbers|
|action|attack|

## Equip
## User