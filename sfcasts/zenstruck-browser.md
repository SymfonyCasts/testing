# Writing Fluent Tests with zenstruck/browser

This `BookRepairTest` is looking a bit gnarly. There's a lot going on here, and a lot of
it isn't really connected. But the biggest problem, to me, is `submitForm()`: we have
to know the underlying *names* of each field to fill them in. Let's improve this test
by refactoring it with zenstruck/browser.

## Installing zenstruck/browser

Over in your terminal, install it with:

```terminal
symfony composer require --dev zenstruck/browser
```

This package provides a fluent interface for your tests, but underneath, it still uses
Symfony's test client.

Before we start the refactor, double-check that all our tests are passing:

```terminal
symfony php bin/phpunit
```

All green: the perfect spot to refactor from.

## Adding `HasBrowser`

In `FeatureTestCase`, add a trait: `use HasBrowser`. This adds a special `browser()`
method to all of our feature tests:



## Refactoring `HomepageTest`

Start with `HomepageTest`. I'll leave the old code there for now, and above it, call
`$this->browser()`. Everything chains from here. First, `->visit('/')` for the
homepage. Then `->assertSuccessful()`. Next comes `->assertSeeIn()`: this checks for
text inside an element. We want to see in the `title` element - that's what
`assertPageTitleContains()` was doing - and it should contain "Starship repair". Then
another `->assertSeeIn()`: the `nav` should contain "Book a repair".

That duplicates the whole test, so delete the old code:



Jump back to the terminal and run the suite again:

```terminal-silent
symfony php bin/phpunit
```

Perfect: still green! I think this reads a little nicer than before... but of course,
that's subjective.

## Refactoring `ShipTest`

Next up: `ShipTest`. One cool thing about zenstruck/browser: you no longer have to call
`createClient()` before creating your data. Remove it from `testShipShow()`, so we
truly create our data first.

Call `$this->browser()`, then `->visit()`: copy the ship's URL from below. Then
`->assertSuccessful()`, and `->assertSeeIn()` with `h1` and "USS Espresso": the ship's
name.

The browser doesn't have an `assertAnySelectorTextContains()`. But in this case, I
don't really care which tag "Latte-class" is in, so use `->assertSee('Latte-class')`.
This doesn't look at the raw response: it looks at the actual *text* inside all the
HTML on the page. That's done, so delete the old code below:



Now `testUnknownShipIs404()`: `$this->browser()`, `->visit()` with the ship's path,
then `->assertStatus(404)`. That's it for this test:



Next, the listing page test. Again, remove the client from the top, so we truly
create all our data first. Then `$this->browser()`, `->visit('/ships')`,
`->assertSuccessful()`, and `->assertSeeIn()` with `h1` and "Ships in dock". Instead of
looking inside the `main` element, use `->assertSee()` with "3 ships currently in dock".

For the ship names, use `->assertSee()` too: `->assertSee('Ship A')`, then duplicate it
twice for Ship B and Ship D. And there's an opposite of `assertSee()`:
`->assertNotSee('Ship C')`:



This test is done too. Perfect.

## Refactoring `BookRepairTest`

Next is `BookRepairTest`, and this is where the browser gets *really* interesting.
Again, remove the client at the beginning, keeping the pre-assertion and creating the
ship. Then call `$this->browser()`, `->visit('/book-repair')`, `->assertSuccessful()`,
and `->assertSeeIn()` with `h1` and "Book a repair".

Filling in and submitting a form with the browser is quite a bit different. You act
like a real user, using the real labels on the page. For the ship, we select it by its
label and choose its *name* instead of its ID: `->selectField('Ship', 'Ship A')`. I think that
reads a lot nicer than grabbing IDs: we created Ship A above, and we're selecting Ship A
from the field.

Next, fill in the email: a text field. Its name is `reporterEmail`, but use the field's
actual label instead: `->fillField('Your email', 'captain@shipshape.space')`. For the
priority, use `->selectField()` too, and pass just the label of the option: `Low`.

Finally, fill in the description. Again, it's not called "description": the label is
"What's wrong?". Use `->fillField()` with `What's wrong` and the description from below.

To submit the form, click the button: `->click('Book repair')`.

One thing that's a little different with the browser: by default, it automatically
follows redirects. So instead of asserting the redirect, we just assert which page
we're now on: `->assertOn()` with the ship's path. We should also check that the page was
successful, which we didn't do before: `->assertSuccessful()`. Then check for the flash
message with `->assertSee()`: at this point, we don't care where it is on the page.

Now delete everything from the old version... except the Foundry assertions at the
bottom:



I don't know about you, but I think that reads a *heck* of a lot better than the
previous version! Let's see if the refactor was correct. Go to your terminal and rerun
the test suite:

```terminal-silent
symfony php bin/phpunit
```

We're good! All our tests pass, and they've all been converted to zenstruck/browser's
fluent interface.

## Switching to `KernelTestCase`

One last, optional thing. Tests using the browser don't need `WebTestCase`, so
`FeatureTestCase` can extend `KernelTestCase` instead:



That's totally up to you. I like it because it removes the huge number of extra
methods `WebTestCase` adds, which we're not using anymore: we're using the browser now.

Next up: let's test the validation errors on this form!
