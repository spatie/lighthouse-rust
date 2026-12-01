# Run Google Lighthouse using Rust

[![Latest version on crates.io](https://img.shields.io/crates/v/spatie-lighthouse.svg?style=flat-square)](https://crates.io/crates/spatie-lighthouse)
[![Tests](https://img.shields.io/github/actions/workflow/status/spatie/lighthouse-rust/ci.yml?branch=main&style=flat-square)](https://github.com/spatie/lighthouse-rust/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/spatie/lighthouse-rust/blob/main/LICENSE.md)
[![Total downloads](https://img.shields.io/crates/d/spatie-lighthouse.svg?style=flat-square)](https://crates.io/crates/spatie-lighthouse)

Run Google Lighthouse from Rust to audit a web page for performance, accessibility, SEO and more.

```rust,no_run
# fn main() -> Result<(), spatie_lighthouse::Error> {
use spatie_lighthouse::Lighthouse;

let result = Lighthouse::url("https://example.com")?.run()?;

let scores = result.scores();
// For example: {"accessibility": 83, "best-practices": 90, "performance": 98, "seo": 92}
# let _ = scores;
# Ok(())
# }
```

## Support us

[<img src="https://spatie.be/github-ad-image/lighthouse-rust.jpg" width="419px" />](https://spatie.be/github-ad-click/lighthouse-rust)

We invest a lot of resources into creating [best in class open source packages](https://spatie.be/open-source). You can support us by [buying one of our paid products](https://spatie.be/open-source/support-us).

We highly appreciate you sending us a postcard from your hometown, mentioning which of our package(s) you are using. You'll find our address on [our contact page](https://spatie.be/about-us). We publish all received postcards on [our virtual postcard wall](https://spatie.be/open-source/postcards).

## Documentation

All documentation is available [on our documentation site](https://spatie.be/docs/lighthouse-rust/v1/introduction).

You can install the package with Cargo:

```sh
cargo add spatie-lighthouse
```

## Testing

```sh
cargo test --locked --all-targets --all-features
cargo test --locked --doc --all-features
```

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) for details.

## Security vulnerabilities

Please review [our security policy](SECURITY.md) on how to report security vulnerabilities.

## Credits

- [Freek Van der Herten](https://github.com/freekmurze)
- [Original PHP package](https://github.com/spatie/lighthouse-php)
- [All contributors](https://github.com/spatie/lighthouse-rust/graphs/contributors)

## License

The MIT License (MIT). See [LICENSE.md](https://github.com/spatie/lighthouse-rust/blob/main/LICENSE.md).
