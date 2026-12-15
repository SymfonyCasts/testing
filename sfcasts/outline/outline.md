# End to End (E2E) App Testing

## Touring the App & Installing the Testing Pack

### Setup

- Follow the README: `symfony composer install`, `symfony console make:migration`,
  `symfony console foundry:load-fixtures`, `symfony serve -d`
- Open the site

### Tour

- Homepage: "Your ship. Every system. OK." - a repair dock for starships
- Click "Ships in dock": 8 ships waiting for repairs, each card shows its fault count
- Point out departed ships (like USS Wanderlust) aren't listed
- Click USS Espresso: model, captain, arrival, 2 reported faults
- Click "Run full diagnostic": systems appear one by one... "2 FAULTS DETECTED"
- Mention: that's JavaScript calling our API - we'll test it near the end of the course
- Click "Book a repair": USS Espresso is already selected
- Submit empty: validation errors
- Fill it in (`quick@espresso.space`, Critical, "Warp core smells like burnt coffee
  beans."), submit: back on the ship page with "Repair ticket SD-0XX filed..."
- Open the profiler's email panel: a confirmation email was queued for the captain
- Mention: critical repairs also sound a red alert to the engineers in the background
- Click "Engineer login": note the demo crew box
- Log in as `scotty@shipshape.space` / `engage`
- "Repair queue" appears in the nav: open tickets, our new critical one included
- Log out
- Visit `/api/ships`: the same ships as JSON
- Visit `/api/tickets`: 401, the API needs a token (we'll test that later)

### The plan

- Every one of these features will get a test - we won't touch the app's code
- Peek at `src/Factory/` and `src/Story/AppStory.php`: Foundry is already installed, but
  only for fixtures (for now!)

### Install the testing pack

- `symfony composer require --dev symfony/test-pack`
- What it brings: PHPUnit, BrowserKit, CssSelector
- What the recipe adds: `phpunit.dist.xml`, `.env.test`, `tests/bootstrap.php`,
  `bin/phpunit`
- Run `symfony php bin/phpunit`: "No tests executed!" - time to write one

## Writing Your First Feature Test with WebTestCase

### Kinds of tests

- Unit: one class, no Symfony, super fast
- Integration: real services from the container, maybe the database
- End-to-end, aka feature tests (what we'll call them): make a request to the app like
  a user would, check the response - that's this course
- Trade-off: slower, but proves the whole feature works

### Naming & organizing

- One sub-directory per test type: `tests/Unit/`, `tests/Integration/`, `tests/Feature/`
- Unit & integration tests: named after the class they test, mirroring the app's
  namespaces (`src/Service/RepairDesk.php` -> `tests/Unit/Service/RepairDeskTest.php`)
- Feature tests: named after the *feature* they test, not a controller
  (`HomepageTest`, `BookRepairTest`)
- Group them in sub-directories only when it helps (`tests/Feature/Api/...`)

### Homepage test

- `symfony console make:test` -> `WebTestCase` -> `Feature\HomepageTest`
- Open `tests/Feature/HomepageTest.php`: `createClient()`, `request('GET', '/')`,
  `assertResponseIsSuccessful()`, `assertSelectorTextContains('h1', 'Hello World')`
- Rename the method to `testHomepageLoads()`
- Run `symfony php bin/phpunit`: fails! Read the failure - our `h1` doesn't say
  "Hello World"
- Change it to `'Every system'`, run again: passing
- Add `assertPageTitleContains('Starship repair')`
- Add `assertSelectorTextContains('nav', 'Book a repair')`
- Run again: green

### No database (yet)

- The homepage doesn't touch the database, so this "just works"
- Tease: the ship page *does* need the database - next chapter

## Testing Pages that Need the Database

### Ship page test

- `make:test ShipTest`, `testShowsShip()`
- Request `/ships/uss-espresso` (the slug from the URL in the browser)
- Assert: successful, `h1` contains "USS Espresso", page shows "Latte-class"
- Run it: fails with a 500 - "no such table: ship"

### The test database

- Our test isn't using the dev database: `DATABASE_URL` has `%kernel.environment%`
  in it, so tests use `var/data_test.db`
- Point out `dbname_suffix: '_test...'` in `doctrine.yaml`: same idea for MySQL or
  Postgres (SQLite already gets its own file)
- That file is empty: no tables, no ships
- Load the fixtures into it: `symfony console foundry:load-fixtures --env=test`
  (it creates the schema too)
- Run again: passing!

### Why this is brittle

- The test only passes because of data it can't see: the fixtures
- Delete `var/data_test.db` (a fresh clone, CI...) and run: broken again until
  someone remembers the command
- Change a fixture (rename USS Espresso, drop a fault) and an unrelated test fails
- Tests that *change* data (booking a repair) leave it behind for the next test and
  the next run
- Fix it next: each test creates exactly the data it needs, on a fresh database

## Database Resets & Test Data with Foundry

### Quick refresher

- Brief: Foundry is covered in the integration testing course
- It's already installed: `src/Factory/` has a factory per entity, and
  `src/Story/AppStory.php` is what `foundry:load-fixtures` loads
- The same factories work inside tests: no fixtures command needed

### Enable Foundry in PHPUnit

- Foundry's recipe adds its PHPUnit extension to `phpunit.dist.xml`... but Foundry was
  installed before the test pack, so that file didn't exist yet
- Re-run the recipe: `symfony composer recipes:install zenstruck/foundry --force -v`
- `git status`: `<bootstrap class="Zenstruck\Foundry\PHPUnit\FoundryExtension"/>` was
  added inside `<extensions>`... but `--force` also overwrote `src/Story/AppStory.php`
  with the recipe's empty story - restore it: `git checkout src/Story/AppStory.php`
- If you took the integration course: we used the `Factories` and `ResetDatabase`
  traits there - since Foundry 2.9 the extension (plus an attribute) replaces them

### A fresh database for each test

- Add `#[ResetDatabase]` to `ShipPageTest`
- Delete `var/data_test.db` to prove we don't need it anymore
- Run: fails with a 404 - the database is created, but it's empty. Exactly what we
  want: the test has to bring its own ship

### Rewrite the ship page test

- At the top of the test, create the ship:
  `ShipFactory::new()->withFaults(SystemType::WarpCore, SystemType::Navigation)->create([...])`
  with `name` "USS Espresso" and `model` "Latte-class"
- Only set what we assert on - the factory fills in the rest
- Request `'/ships/'.$ship->getSlug()` instead of a hardcoded URL
- Run: passing!
- Everything the test checks is set up right there in the test: nothing hidden in
  fixtures, and nothing left behind for the next test

### Unknown ship: 404

- Add a second test: `testUnknownShipIs404()`
- No ship to create: request `/ships/uss-nope`
- `assertResponseStatusCodeSame(404)`
- Run: both passing. Thanks to the reset, we *know* no ship from the previous test
  is still around
- Tease: next, test the ships in dock listing with a few ships at once

## Testing the Ships in Dock Listing

- Open `/ships` in the browser. Show the count and cards, then point out that USS
  Wanderlust is missing even though it's in the fixtures.
- Open `src/Story/AppStory.php`: USS Wanderlust uses `departed()`. Then show
  `ShipRepository::findInDock()` - it keeps only `ShipStatus::InDock`. That's the
  behavior to test.
- Return to the existing `tests/Feature/ShipTest.php`. Its `#[ResetDatabase]` already
  applies to the new test. Add `testShipsInDock()` below the other methods. Create the
  client first, then Ship A, Ship B, Ship C, and Ship D. Choose Ship C as the departed
  one:

```php
public function testShipsInDock(): void
{
    $client = static::createClient();

    ShipFactory::createOne(['name' => 'Ship A']);
    ShipFactory::createOne(['name' => 'Ship B']);
    ShipFactory::new()->departed()->create(['name' => 'Ship C']);
    ShipFactory::createOne(['name' => 'Ship D']);

    $client->request('GET', '/ships');

    $this->assertResponseIsSuccessful();
    $this->assertSelectorTextContains('h1', 'Ships in dock');
}
```

- Run the test: it passes. Open `templates/ship/index.html.twig` to show the count
  above the `ul` and each ship name in an `h2` inside an `li`.
- Add assertions for the count and the three listed names. Ship C must be absent
  because it departed:

```php
$this->assertSelectorTextContains('main', '3 ships currently in dock');
$this->assertSelectorCount(3, 'main ul > li');
$this->assertAnySelectorTextSame('main ul h2', 'Ship A');
$this->assertAnySelectorTextSame('main ul h2', 'Ship B');
$this->assertAnySelectorTextSame('main ul h2', 'Ship D');
$this->assertSelectorTextNotContains('main', 'Ship C');
```

- Run the full suite. The test checks which ships appear, regardless of their order.
- Before writing more feature tests that use the database, create
  `tests/Feature/FeatureTestCase.php`. Put `#[ResetDatabase]` on this base class so
  tests extending it get a fresh database:

```php
<?php

namespace App\Tests\Feature;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
use Zenstruck\Foundry\Attribute\ResetDatabase;

#[ResetDatabase]
abstract class FeatureTestCase extends WebTestCase
{
}
```

- Change `ShipTest` to extend `FeatureTestCase`, and remove its `#[ResetDatabase]`
  attribute and the `WebTestCase` and `ResetDatabase` imports. Run the suite again
  to show its database-backed tests still pass.
- Tease: next, fill out and submit the booking form

## Submitting Forms with the BrowserKit Client

- Open `/book-repair` in the browser. Pick USS Espresso, enter an email and a repair
  description, choose Low priority, and submit. Show the ship page we land on. Now
  automate that form submission in a feature test.
- Create `tests/Feature/BookRepairTest.php`, extending `FeatureTestCase` from the
  previous chapter. Import `ShipFactory`, `RepairTicketFactory`, and
  `TicketPriority`. Start `testBooksRepair()` by creating the client before the ship,
  then request the form page:

```php
class BookRepairTest extends FeatureTestCase
{
    public function testBooksRepair(): void
    {
        $client = static::createClient();
        $ship = ShipFactory::createOne(['name' => 'Ship A']);

        $client->request('GET', '/book-repair');

        $this->assertResponseIsSuccessful();
        $this->assertSelectorTextContains('h1', 'Book a repair');
    }
}
```

- Run the test. Inspect the rendered form's `name` attributes: the fields belong to
  `book_repair`. Group the values under that form name so the inner keys are just
  `ship`, `reporterEmail`, `priority`, and `description`. The ship select needs its
  database ID, and the Low priority radio choice uses the value `low`:

```php
$client->submitForm('Book repair', [
    'book_repair' => [
        'ship' => (string) $ship->getId(),
        'reporterEmail' => 'captain@shipshape.space',
        'priority' => 'low',
        'description' => 'The warp core hums in B-flat.',
    ],
]);
```

- Assert that the POST redirects to the ship, then follow it and check the rendered
  success flash. Match the message without hardcoding the generated ticket number:

```php
$this->assertResponseRedirects('/ships/'.$ship->getSlug());
$client->followRedirect();
$this->assertSelectorTextContains('main', 'filed for Ship A. Our engineers are on it!');
```

- Add checks that the POST created one ticket with the submitted values:

```php
RepairTicketFactory::assert()->count(1);
$ticket = RepairTicketFactory::first();
$this->assertSame($ship, $ticket->getShip());
$this->assertSame('captain@shipshape.space', $ticket->getReporterEmail());
$this->assertSame('The warp core hums in B-flat.', $ticket->getDescription());
$this->assertSame(TicketPriority::Low, $ticket->getPriority());
```

- Run the suite. Point out that `submitForm()` handles the button and submit step,
  while the form name, ship ID, and priority value still come from the HTML.
- Tease: next, rewrite this test with `zenstruck/browser` so it reads like the steps
  we took in the browser

## Writing Fluent Tests with zenstruck/browser

- Show `BookRepairTest` again: the nested `book_repair` array, the ship ID, the
  priority value... all copied out of the HTML. zenstruck/browser lets the test fill in
  the form like a user: by labels.
- Install it: `symfony composer require --dev zenstruck/browser`
- Add the `HasBrowser` trait to `FeatureTestCase`. Every feature test now has
  `$this->browser()`:

```php
use Zenstruck\Browser\Test\HasBrowser;

#[ResetDatabase]
abstract class FeatureTestCase extends WebTestCase
{
    use HasBrowser;
}
```

- Refactor `HomepageTest` first. One fluent chain, no `$client` or `$crawler`:

```php
public function testHomepageLoads(): void
{
    $this->browser()
        ->visit('/')
        ->assertSuccessful()
        ->assertSeeIn('title', 'Starship repair')
        ->assertSeeIn('nav', 'Book a repair')
    ;
}
```

- Run the suite: green.
- Refactor `ShipTest::testShipShow()`. Create the ship first: `browser()` doesn't care
  that the kernel is already booted, so the "create the client first" rule is gone.
  `assertSee()` checks the whole page, so it replaces `assertAnySelectorTextContains()`:

```php
$ship = ShipFactory::createOne([
    'name' => 'USS Espresso',
    'model' => 'Latte-class',
]);

$this->browser()
    ->visit('/ships/'.$ship->getSlug())
    ->assertSuccessful()
    ->assertSeeIn('h1', 'USS Espresso')
    ->assertSee('Latte-class')
;
```

- `testUnknownShipIs404()`:

```php
$this->browser()
    ->visit('/ships/uss-espresso')
    ->assertStatus(404)
;
```

- `testShipsInDock()`: the ships stay the same. `assertSee()` and `assertNotSee()`
  replace the "any selector" assertions:

```php
$this->browser()
    ->visit('/ships')
    ->assertSuccessful()
    ->assertSeeIn('h1', 'Ships in dock')
    ->assertSee('3 ships currently in dock')
    ->assertElementCount('main ul > li', 3)
    ->assertSee('Ship A')
    ->assertSee('Ship B')
    ->assertSee('Ship D')
    ->assertNotSee('Ship C')
;
```

- Run the suite: green.
- Refactor `BookRepairTest`, the big payoff. Fill in each field by its label, just like
  in the browser: pick the ship by name, the priority radio by its label. Click the
  button by its text:

```php
$this->browser()
    ->visit('/book-repair')
    ->assertSuccessful()
    ->assertSeeIn('h1', 'Book a repair')
    ->selectField('Ship', 'Ship A')
    ->fillField('Your email', 'captain@shipshape.space')
    ->selectField('Low')
    ->fillField('What\'s wrong?', 'The warp core hums in B-flat')
    ->click('Book repair')
    ->assertOn('/ships/'.$ship->getSlug())
    ->assertSee('filed for Ship A. Our engineers are on it!')
;
```

- Point out: redirects are followed automatically, so `assertOn()` checks where we
  landed. No form name, no ship ID, no `low` value.
- The `RepairTicketFactory` pre-assertion and the database assertions stay exactly as
  they are.
- Run the suite: green.
- Nothing calls `createClient()` or uses `WebTestCase`'s assertions anymore. Switch
  `FeatureTestCase` to extend `KernelTestCase`: that's all the browser needs:

```php
use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;

#[ResetDatabase]
abstract class FeatureTestCase extends KernelTestCase
{
    use HasBrowser;
}
```

- Run the suite one last time: still green.
- Tease: next, submit a bad booking and test the validation errors
