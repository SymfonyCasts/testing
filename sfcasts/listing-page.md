---
challenges:
    - key: departed-ship-in-listing
      question: |
          The listing test creates four ships and departs Ship C. Why bother creating a ship
          that shouldn't show up at all?
      answers:
          - To prove the page *hides* departed ships, not just that it lists ships
          - Foundry needs at least four ships to fill the listing page
          - A departed ship is required for the "3 ships currently in dock" text to appear
          - To slow the test down so the page has time to render
      explanation: |
          A listing test is only half done if it checks what shows up. Adding something that
          *shouldn't* appear, then asserting it's not there, proves the page filters
          correctly.
    - key: feature-test-case-base-class
      question: |
          Why create an abstract `FeatureTestCase` with `#[ResetDatabase]` on it, and have
          every feature test extend it?
      answers:
          - Every feature test gets a fresh database without remembering to add the attribute to each class
          - PHPUnit only runs test classes that extend an abstract class
          - "`#[ResetDatabase]` doesn't work on classes that extend `WebTestCase` directly"
          - It makes all the feature tests share a single kernel, so they run faster
      explanation: |
          Attributes on a parent class are inherited, so one `#[ResetDatabase]` covers every
          feature test. New test classes just extend `FeatureTestCase` and the reset is
          already in place.
---

# Testing a Listing Page

Now let's test our ships listing page: "Ships in dock". In our dev environment, there
are eight starships in dock. But open `src/Story/AppStory.php`: we're actually
creating *more* than eight ships here. Some of them use `departed()`, a state on
`ShipFactory` that... departs the ship. A departed ship isn't listed on this page, so
our test has to account for that.

## Creating Ships A, B, C & D

Instead of a new test class, build this right into our existing `ShipTest`. Add a new
method: `public function testShipsInDock()`. First, create the client with
`$client = static::createClient()`.

Now, create four starships. Call `ShipFactory::createOne()`, and all we need for this
one is the name: `'name' => 'Ship A'`. When I'm testing a listing, I like naming
things A, B, C... It makes it really clear what's supposed to show up on the page.
Duplicate this three times for Ship B, Ship C and Ship D.

Let's make Ship C departed: one right in the middle. For this one, we need to set
that state on the factory. Change `createOne()` to `new()` to get the factory itself,
then call `->departed()` on it, and finally `->create()`:

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-listing-test", "file": "tests/Feature/ShipTest.php", "lines": "7-8,33-40,52-53"}) ]]]

So we have four ships, and one of them has departed. Our test should see Ship A, B and
D... but *not* Ship C.

## Asserting on the Page

Copy the `$client->request()` line from above and paste it down here. We don't need to
set it to a `$crawler` since we're not actually using a crawler. Make
this a `GET` request to `/ships`.

What should we check? Back on the page, the `h1` says "Ships in dock", and there's a
little subheader below it that tells you how many ships are in dock. That's a good
thing to test too.

First, make sure the response was successful: `$this->assertResponseIsSuccessful()`.
Then, `$this->assertSelectorTextContains()` with `h1` and "Ships in dock".

For the subheader, write `$this->assertAnySelectorTextContains()`. I know this whole
thing is inside a `main` tag, and that's a great generic selector when you just want
to know if some text exists on the page: use the wrapper element. You could even use
`body`. It should contain "3 ships currently in dock":

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-listing-test", "file": "tests/Feature/ShipTest.php", "lines": "7-8,33-34,41-46,52-53"}) ]]]

Before going any further, make sure this passes. Run the whole test suite:

```terminal
symfony php bin/phpunit
```

Cool: it passes!

## Checking the Ship Names

Next, let's assert that we see the right ship names. To find out how they're listed,
right-click on one and choose "Inspect". The name is in an `h2` tag, inside a list
item, in an unordered list, inside `main`. We can use that to drill down in our
selector.

Write `$this->assertAnySelectorTextContains()` with `main ul h2`. That should be good enough.
It should contain "Ship A". Duplicate this for Ship B, then again
for... remember, we shouldn't see Ship C, so this one is Ship D.

To make sure we *can't* see Ship C, use `assertAnySelectorTextNotContains()`: pass
`main` and "Ship C":

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-listing-test", "file": "tests/Feature/ShipTest.php", "lines": "7-8,33-34,48-53"}) ]]]

Jump back to the terminal and rerun the tests:

```terminal-silent
symfony php bin/phpunit
```

That passed! And we can double-check it's actually running the new assertions: before,
we had 16 assertions, and now we have 24.

## A Base `FeatureTestCase`

Before we go any further, I don't want to add `#[ResetDatabase]` to *every* test class.
A best practice is to create a base class for all your feature tests. In the `Feature/`
directory, create a new PHP class called `FeatureTestCase`. Make it `abstract`, have it
extend `WebTestCase`, and add the `#[ResetDatabase]` attribute above it:

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-listing-test", "file": "tests/Feature/FeatureTestCase.php", "lines": "1-11"}) ]]]

Now, in `ShipTest`, extend `FeatureTestCase` instead. Remove `#[ResetDatabase]`, since
that's inherited from the parent class, and remove those two imports:

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-listing-test", "file": "tests/Feature/ShipTest.php", "lines": "7-8,53"}) ]]]

Our `HomepageTest` doesn't use the database, but it's fine for it to extend
`FeatureTestCase` too. Do that, and remove the `WebTestCase` import:

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-extend-test", "file": "tests/Feature/HomepageTest.php", "lines": "5-6,16"}) ]]]

Next up: a test that interacts with the page by submitting a form!
