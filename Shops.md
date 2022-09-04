Shops are a way of getting items easily, but also to sell your resources.

## Admin Shop
The classic shop, here you can sell some of your resources, such as ores, crops and mob drops. Here you can also buy spawners with XP, and dungeon keys. Use ``/shop [category]`` to access it.

## Vote Shop
In this special shop you can find op items. You use votecoins as currency, to check your balance do ``/votecoins``. You can get votecoins by voting for the server, you can do it by doing ``/vote``, but also in crates. Use ``/voteshop`` to access it.

## Donate Shop
This shop is available for everyone, you can buy op items with donatecoins, to check your balance do ``/donatecoins``. You can get donatecoins when buying a rank in the server or in the crates. Use ``/donateshop`` to access it.

## Live Auction
This is useful when you want to sell something fast. When you start a chat auction, you can set a starting price, then players will have to bid (``/bid [amount]``, if you don't input an amount, the default increment will be bidded) until the time ends, the player with the highest bid gets the item and the seller gets a 90% of the final price. If you want to auction an item, put the desired item in your hand and use ``/auc start <amount> <intial-price> [increment] [autobuy]``. Being ``amount`` the amount of items you are selling, the ``intial price`` starter price, the ``increment`` the minimun amount of money that can be bidded and the ``autobuy`` if you want to sell the item to the highest bidder automatically.

## Auction House 
Works similar to live auction but the items you auction will be displayed in menu in the Auction House, ``/ah`` to access it. Once the item expires, if nobody has bought it you will be able to get it back. If you want to sell something, hold it in your hand and do ``/ah sell <price> [amount]``.

## Player Shops
These are shops any player can make at their island. This is useful when you want to buy or sell an item or block.

### How to create a chest shop
Start by placing a chest (Empty if you want to buy items or full of the items you want to sell), then you will have to put a sign, follow the example:

![Sign Example](https://github.com/iamkingclutch3/Guildcraft-SkyBlock/blob/main/assets/example-sign.png?raw=true)


Here is the format you have to follow:

![Sign Format](https://github.com/iamkingclutch3/Guildcraft-SkyBlock/blob/main/assets/format-sign.png?raw=true)

First the name of the shop owner, if you leave it blank, it will be automatically filled
Second is the amount of items you want to sell or buy per player click
Third is the price of the item, if you put ``B 200`` that means you are selling the item for $200, if you put ``S 100`` that means you are buying the item for $100 you can also put ``B 200 : S 100`` if you want to buy and sell at the same time, depending if the players right click or left click.