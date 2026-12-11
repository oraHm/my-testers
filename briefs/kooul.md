# Brief: Kooul (food delivery, test server)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the goal and the budget change.

- This APK talks to a test server: orders are fake, no restaurant or courier is
  involved. Placing an order with cash on delivery is allowed and expected.
  Never enter a card number.
- Log in with a Moroccan phone number: salma uses `0600000001`, youssef uses
  `0600000002` (type `+212600000001` / `+212600000002` if the field wants the
  country code). Any SMS code works: type `123456`.
- Budget: about 60 actions instead of 30. The flow is long; stop earlier only on
  a crash or a step you cannot pass after 4 different attempts.
- Note at each step how long it took to understand what to do: a step that needs
  several tries is a finding, even if you got through.

## salma: pizza, by category

1. Log in, then set up your delivery address (Casablanca).
2. On the home screen, open the food category, then filter by pizza.
3. Open 3 or 4 stores and browse each one: menu, prices, delivery fee and time.
4. Pick one store and say why. Add two different items to the cart.
5. Go to checkout, check the address, items, fees and total, choose cash on
   delivery and place the order.
6. Look at the order confirmation and the order's status screen.

## youssef: burgers, by search

1. Log in, then set up your delivery address (Casablanca) if the app asks.
2. Use the search feature: search for burgers (try `burger`, then `Burger` and
   `burgers` if the first gives nothing).
3. Open a store from the results and pick two burgers. On each, choose add-ons
   and options (size, sauce, extras): check that the price updates.
4. Open the cart and check both burgers with their add-ons and the total.
5. Go to checkout, choose cash on delivery and place the order.
6. Look at the order confirmation and the order's status screen.

## Also check (any persona)

- Prices and totals in MAD add up: items + add-ons + delivery fee = total.
- French texts: cut-off labels, untranslated English, wrong accents.
- What happens with Back in the middle of checkout: is the cart kept?
