---
challenges:
    - key: submit-form-nested-array
      question: |
          Inspecting the email field shows `name="book_repair[reporterEmail]"`. How do you
          pass this field's value to `$client->submitForm()`?
      answers:
          - "As a nested array: `['book_repair' => ['reporterEmail' => '...']]`"
          - "As a flat key: `['reporterEmail' => '...']`, since the form name is added automatically"
          - "Using the field's label: `['Your email' => '...']`"
          - "Using the field's CSS id: `['#book_repair_reporterEmail' => '...']`"
      explanation: |
          Symfony names fields like an array in HTML: the form name, then the field name in
          brackets. Mirroring that with a nested array, form name on the outside and field
          names inside, fills in exactly the right fields.
    - key: follow-redirect-after-submit
      question: |
          Right after `$client->submitForm()`, you assert the success flash message is on the
          page... and it fails, even though the `RepairTicket` was created. What's missing?
      answers:
          - "`$client->followRedirect()`: the test client stops at the redirect instead of following it"
          - "`$client->request('GET', '/')` to reload the page from scratch"
          - A short `sleep()` so the flash message has time to be saved
          - "`#[ResetDatabase]` on the test class, so the flash message gets saved"
      explanation: |
          By default, Symfony's test client doesn't follow redirects, so after submitting
          you're still looking at the redirect response. Assert the redirect, call
          `followRedirect()`, and then you're on the page that shows the flash message.
---

# Submitting Forms with the BrowserKit Client

Let's create a test that fills out the "Book a repair" form, then confirms a ticket was
created. First, see what it looks like in the browser. Choose a ship, use
`quick@espresso.space` for the email, set the priority to "Low", and for the
description: "The warp core hums in B-flat". Click "Book repair" and... we get a flash
message. That's a good thing to assert on. Our test will also make sure the ticket was
created in the database.

## The `BookRepairTest`

This gets a new test class. We could use the maker, but I'll create it manually: in
the `Feature/` directory, create a new PHP class called `BookRepairTest`. Make it extend
our new `FeatureTestCase`. That's all we need to do for every new feature test class now: the
database reset is already in place.

Add a new test method: `public function testBooksRepair()`. Start by creating the
client: `$client = static::createClient()`.

The first thing I want is a *pre-assertion*. We know the database is being reset, but
let's prove it. This test will create a repair ticket, so grab `RepairTicketFactory`, call
`assert()` on it, and then `empty()`. It's a sanity check that there are no tickets
when the test starts.

Next, create a ship: `$ship = ShipFactory::createOne()` with `'name' => 'Ship A'`. Then,
`$client->request()`: a `GET` request to `/book-repair`.

Add some quick sanity checks: `$this->assertResponseIsSuccessful()`. Back in the
browser, hit "Book a repair": the `h1` says "Book a repair". So,
`$this->assertSelectorTextContains()` with `h1` and "Book a repair":

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-initial-test", "file": "tests/Feature/BookRepairTest.php", "lines": "1-23"}) ]]]

There's more to do in this test, but let's run it now to get some quick feedback:

```terminal
symfony php bin/phpunit
```

That works: we're in a good spot.

## Submitting the Form

Now we need to submit the form. Do this with `$client->submitForm()`. Its first
argument selects the form, and the easiest way is by its submit button: "Book repair".
The second argument is an array of the data we want to submit.

This part is a little tricky. Inspect the email field in the browser. The form's name
is `book_repair`, and this field's name is `book_repair[reporterEmail]`. That's how
Symfony builds forms: it's like a flattened array in HTML. Our test has to follow the same
structure, but we can use a nested array. For the second argument of `submitForm()`, use an array
with a `book_repair` key: the form name. Its data uses the names inside the brackets.

The first field is `book_repair[ship]`, so add `ship`. It's a dropdown, so the value is
the ship's ID, as a string: `$ship->getId()`. The next field is
`reporterEmail`: set it to `captain@shipshape.space`. Then comes the priority. These
are radio buttons, all named `book_repair[priority]`, and each one has a `value`. Set
`priority` to `low`. The last field is the description textarea: set `description` to
"The warp core hums in B-flat":

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-extend-test", "file": "tests/Feature/BookRepairTest.php", "lines": "9-12,23-31,45-46"}) ]]]

## Redirects & the Flash Message

When this form submits, it redirects. Assert that with
`$this->assertResponseRedirects()`. We can pass where it should redirect to.
After submitting, we land on the ship page, so pass `'/ships/'.$ship->getSlug()`.

Submitting the form doesn't automatically *follow* the redirect: it's intercepted. To
follow it, call `$client->followRedirect()`.

Now check the flash message with `$this->assertSelectorTextContains()`, looking inside
`main`. We could check inside the flash element itself, but let's just make sure the
text exists. The flash also has the ticket number, but I'll keep it super simple and
check the end of the message: "filed for Ship A. Our engineers are on it!". That makes
sure the ship is included:

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-extend-test", "file": "tests/Feature/BookRepairTest.php", "lines": "9-12,32-35,45-46"}) ]]]

A reminder: you don't have to test *everything* on the page. Do what makes sense for
you.

Let's stop here. We still want to check that the ticket was created in the database,
but first make sure this passes:

```terminal-silent
symfony php bin/phpunit
```

A failure! It points at line 34 of `BookRepairTest`... and I just have a typo: the
page's flash says "filed for Ship A", and I wrote "file". I'll fix that and rerun the tests:

```terminal-silent
symfony php bin/phpunit
```

All good!

## Database Assertions

Next, some database assertions. First, do the opposite of our pre-assertion: assert
there's now *one* ticket with `RepairTicketFactory::assert()->count(1)`.

Then, fetch that ticket so we can make assertions on it. We know there's only one, so
write `$ticket = RepairTicketFactory::first()`. That's definitely the one
that was just created.

Now write `$this->assertSame()` with our ship from above, `$ship->getId()`, and
`$ticket->getShip()->getId()`. Then `$this->assertSame()` with
`captain@shipshape.space` and `$ticket->getReporterEmail()`. Another
`$this->assertSame()`: copy the description text from above, and compare it to
`$ticket->getDescription()`. The last one is the priority: `$this->assertSame()` with
`TicketPriority::Low` and `$ticket->getPriority()`:

[[[ code_block({"sha": "1aadf8b8e8b12dace70110ef14e7ad7e208948c9", "step": "6-extend-test", "file": "tests/Feature/BookRepairTest.php", "lines": "5,9-12,36-46"}) ]]]

This makes sure everything we filled in on the form ended up on the new ticket in the
database. Run the tests again:

```terminal-silent
symfony php bin/phpunit
```

We're good! 37 assertions compared to 32 before.

I don't know about you, but submitting the form with Symfony's BrowserKit client feels
pretty verbose. Next up: let's refactor this into a more fluent interface with
zenstruck/browser!
