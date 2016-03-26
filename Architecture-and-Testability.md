Keep it simple.

- **Testing goal:** unit test everything. Test everything reasonable. Don't test HaxeFlixel.
- **Isolation:** keep code that interacts with HaxeFlixel separate from game logic code.
- **Crafty-style Classes:** Entities have a collection of components, and interaction code. (eg. on input, or on this event, change my sprite to x or tell my health to deduct by y). They probably extend `FlxSprite` et all.
- **Message passing:** To test entity classes, create a `FlxState`, add your `Player`, and call `receive(LEFT_KEY)` etc. to test it. Functional testing is hard.