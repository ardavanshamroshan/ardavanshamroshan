<div align="center">
  <img src=".github/readme/banner.png" alt="Ardavan Shamroshan" width="100%">
</div>

<p align="center"><a href="#laravel-tools-i-maintain">Laravel tools</a> · <a href="#laravel-for-go-contributions">Laravel for Go</a> · <a href="#checkout-case-study">Checkout case study</a> · <a href="#experience-and-teaching">Experience</a></p>

I’m **Ardavan Shamroshan**, a **Software Engineer at HamrahGold**, where I build microservices in **Go and PHP (Laravel)**. I write about what happens when a database replica falls behind or a client retries a purchase after losing the response.

[Portfolio](https://ardavanshamroshan.ir/) · [LinkedIn](https://www.linkedin.com/in/ardavanshamroshan/) · [Email](mailto:ardavanshamroshan@yahoo.com) · [Packages and guides](https://ardavanshamroshan.github.io/)

## Laravel tools I maintain

**[Filament File Explorer](https://github.com/ardavanshamroshan/filament-file-explorer)** lets people browse folders, upload files and pick attachments for a record in Filament 4 and 5. It uses Spatie Media Library.  
[See the interface](https://ardavanshamroshan.github.io/filament-file-explorer/#screenshots) · [Install the plugin](https://filamentphp.com/plugins/ardavan-shamroshan-file-explorer) · [Packagist](https://packagist.org/packages/ardavan/filament-file-explorer)

**[Laravel Quality](https://github.com/ardavanshamroshan/laravel-quality)** is a set of eight skills for Codex and Cursor. Start with a read-only review, then try the Eloquent example. Loading customers up front cuts 21 queries to 2 for the same 20 orders.  
[Install the review skill](https://github.com/ardavanshamroshan/laravel-quality#start-with-a-read-only-review) · [Run the example](https://github.com/ardavanshamroshan/laravel-quality/tree/main/examples/orders) · [راهنمای فارسی](https://ardavanshamroshan.github.io/ai-skills/fa/skills/laravel-quality)

## Laravel for Go contributions

- **Replica lag** · I reproduced a stale read on PostgreSQL that let a user join an archived team. I [proposed sending only the affected validation queries to the primary](https://github.com/laravel/go-framework/pull/730).
- **Concurrent writes** · I [reported a race in `model.Sync`](https://github.com/laravel/go-framework/issues/763) that left a post with no tags even though each editor kept one and both saves succeeded.
- **Error handling** · I proposed fixes for [lost listener errors after an insert](https://github.com/laravel/go-framework/pull/729) and [a maintenance page returning 200 instead of 503](https://github.com/laravel/go-framework/pull/699).

[All pull requests](https://github.com/laravel/go-framework/pulls?q=is%3Apr+author%3Aardavanshamroshan) · [Issue reports](https://github.com/laravel/go-framework/issues?q=is%3Aissue+author%3Aardavanshamroshan)

## Checkout case study

**[What happens when a checkout request arrives twice?](https://github.com/ardavanshamroshan/ardavanshamroshan/blob/main/notes/checkout-retries.md)**  
A customer buys the last item and loses the connection. Should a retry say “sold out”? I walk through the transaction, the unique index and the tests in [iSib Store](https://github.com/ardavanshamroshan/isib-store), my Laravel sample storefront.

### Reproduce the retry

In a [local iSib Store checkout](https://github.com/ardavanshamroshan/isib-store#installation) configured for testing, run the two [idempotency scenarios](https://github.com/ardavanshamroshan/isib-store/blob/main/tests/Feature/Checkout/IdempotencyTest.php).

```bash
php artisan test --filter=Idempotency
```

Replaying the same purchase should return the original order ID. Reusing the key for a different product should return HTTP 409. Both tests check what happened to stock.

## Experience and teaching

As **Tech Lead and CTO at Arka Modern Technologies**, I built APIs connecting shopping, credit and repayments in Dareem. At **IraCode**, I led development teams working on crisis management and education platforms.

I publish practical guides to [database transactions](https://ardavanshamroshan.github.io/database-engineering-fundumentals/fundamentals/02-acid), [system design](https://ardavanshamroshan.github.io/system-design/) and [SOLID in Python](https://github.com/ardavanshamroshan/designpatterns).

<details>
<summary>Earlier roles, Python tools and AI workflows</summary>

- **Faraz E-Commerce** · I developed REST APIs for admissions at Khuzestan Science & Technology Park.
- **APA Cybersecurity Center** · I taught PHP and Laravel at Shahid Chamran University of Ahvaz.
- **Python** · [Forge Kit](https://github.com/ardavanshamroshan/forge-kit) scaffolds FastAPI apps with a shared [runtime](https://github.com/ardavanshamroshan/forge-runtime) and [CLI](https://github.com/ardavanshamroshan/forge-console). [pydd](https://pypi.org/project/pydd-web/) and [pydump](https://pypi.org/project/pydump-dd/) bring Laravel-style `dd()` to the browser and terminal.
- **AI workflows** · [Model Routing](https://github.com/ardavanshamroshan/model-routing) recommends a model for a coding task. [Farsi RTL](https://github.com/ardavanshamroshan/ai-skills/tree/main/farsi-rtl-responses) keeps Persian prose readable alongside code.

</details>

I teach Laravel in Persian on [Larapods](https://www.youtube.com/watch?v=ckVvxz8DCyI) and write [English and Persian guides to AI tools](https://ardavanshamroshan.github.io/ai-skills/).
