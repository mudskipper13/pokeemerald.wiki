# Table of Contents

- [Overview](#overview)
- [How to use](#how-to-use)
  - [Script setup](#script-setup)
  - [Item setup](#item-setup)
  - [Seller graphics setup](#seller-graphics-setup)

# Overview

Ever since `v1.4.0-vanilla`/`v1.4.0-rhh`, the Shop UI includes the ability to use either the Game Corner's Coins or Battle Frontier's Battle Points (or BPs) as the currency instead of PokeDollar.

This page compiles several things to keep in mind in order to use these currencies.

# How to use

## Script setup

Within a script (`martGuy:`/`script martGuy {}`), you'll need to use `coinmart` for Coins-based shop, or `battlepointmart` for BPs-based shops. Some super basic examples below:

Poryscript:
```
mart goods {
  ITEM_POKEBALL,
  ITEM_POTION
}

script coinGuy {
  coinmart(goods)
}

script bpGuy {
  battlepointmart(goods)
}
```

INC/Vanilla:
```
goods:
  .2byte ITEM_POKEBALL
  .2byte ITEM_POTION
  pokemartlistend

coinGuy:
  coinmart goods
  end

bpGuy:
  battlepointmart goods
  end
```
Without any extra modifications, ALL items has 0 as both their coins/bp prices, so you'll have to tweak them on your own. As for how to do so, continue reading below.

## Item setup

By default, ALL items has 0 as both their coins and bp prices. This is because C defaults to 0 to any fields that's not explicitly set.

Now, in order to make them has actual price, you just need to add `.coinPrice` and `.bpPrice` fields into the item you want to add the price for.

Say, I'd like the item Potion to have 10 coins as its price. First, we'll go to the big array that holds most (if not all) data for the items. For vanilla, it's `gItems` and for expansion it's `gItemsInfo`. Look for `ITEM_POTION`'s data there, and once you found it do this:
```diff

     [ITEM_POTION] =
     {
         .name = _("Potion"),
         ... other fields here ...
+        .coinPrice = 10
     },

```
And you should be good to go! BP price should be more or less the same, but with the `.bpPrice` field instead of `.coinPrice`.

## Seller graphics setup

The way the Seller graphics works with the new Coins/BPs shop is by using alternate tileset. So, you'd have around 3 tileset with each having different currency text. You'll need to make sure each currency's symbol fits into the same enough tiles. You can see the default shipped tileset in `graphics/new_shop/` for some examples.

If no tileset was explicitly specified for said Seller, the interface will load the default tileset for that currency instead.

In order to add a new currency tileset, you just need to add `.menuCoinGfx`/`.menuPointGfx` like so:
```diff
     [SELLER_JERRY] = {
         ... stuff ...
         .menuGfx = sNewShopMenu_SellerMenuGfx_Jerry,
+        .menuCoinGfx = sNewShopMenu_SellerMenuCoinGfx_Jerry,
+        .menuPointGfx = sNewShopMenu_SellerMenuPointsGfx_Jerry,
         .menuPal = sNewShopMenu_SellerMenuPal_Jerry,
         ... other stuff ...
```
Be sure to define them the same way as how you do for `menuGfx`; just pointing into a different .png tileset, of course.
