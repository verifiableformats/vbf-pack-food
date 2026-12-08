# food

Menus, options, tables, orders, a cart and a kitchen, for a place that serves food, in the
[Verifiable Build Format](https://verifiableformats.org/vbf/). Prices are whole cents.

Its rules check what a person trusts a menu and an order for: every item has a price, diets agree with allergens,
required options offer something and are always chosen, and every line charges the item plus the choices it picked.
The last two come from failures seen while testing existing tools on a real menu.

Specification: [parts](https://verifiableformats.org/vbf/specification/v0/parts#the-food-pack) and
[data](https://verifiableformats.org/vbf/specification/v0/data#the-food-pack).

## Use it

A VBF file names the pack, at an exact version, in `uses`:

```json
{ "$schema": "vbf/0", "uses": ["app@0.1.0", "food@0.1.0"] }
```

It depends on `core@0.1.0` and `app@0.1.0`. The [verifier](https://github.com/verifiableformats/verifier) checks a file
with it:

```sh
verify check app.vbf.json --pack <core> --packs <folder with the packs>
```

## Problems

Each problem has a code that does not change and at least one example in [`examples/fail/`](examples/fail) that must
fail with it.

| Code | The problem |
| ---- | ----------- |
| `food.shape` | A menu item, option, table, order, menu, cart or kitchen does not have the fields of its kind, such as a negative price or an unknown status. |
| `food.data.one` | The file has more than one entity of menu items, tables or orders. |
| `food.item.price` | The item has no price. |
| `food.item.allergens` | The item's diet says it is free of something its allergens say it contains. |
| `food.modifier.required-has-choices` | The option is required and offers nothing to choose. |
| `food.modifier.max` | The option allows more picks than it has choices. |
| `food.order.table` | The order is for a table that does not exist. |
| `food.order.item` | An order line is for an item not on the menu. |
| `food.order.choice` | An order line picks a choice its item does not offer. |
| `food.order.choice-max` | An order line picks more choices than the option allows. |
| `food.order.required-choice` | An order line leaves a required option unchosen. |
| `food.order.line-price` | An order line does not charge the item plus the choices it picked, times the quantity. |
| `food.order.total` | The order total is not the sum of its lines. |
| `food.menu.items` | The menu does not show an entity of menu items. |
| `food.cart.orders` | The cart does not keep its orders in an entity of orders. |
| `food.cart.tables` | The cart does not take its tables from an entity of tables. |
| `food.kitchen.orders` | The kitchen does not show an entity of orders. |
| `food.kitchen.staff` | The kitchen is on a screen anyone can open without signing in. |

## Check the pack

With the verifier's `verify` command on the path, Node.js 20 or later, and a folder holding the packs it is checked
with (`core`, `app`):

```sh
PACKS=../packs node tools/check.mjs
```

It runs every example in [`examples/cases.json`](examples/cases.json) and confirms that every rule has a problem above
and an example that fails with it. CI does the same with the versions pinned in
[`.github/workflows/check.yml`](.github/workflows/check.yml).

## License

[Apache 2.0](LICENSE).
