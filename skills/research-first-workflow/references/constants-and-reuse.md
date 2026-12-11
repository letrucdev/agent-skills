# Constants holders and reuse, by language

Use the project's existing holder first. These shapes are for when a holder must be created or extended.

## Java / Kotlin (Spring and others)

- One non-instantiable class per feature, e.g. `BookingTexts`: `public final class` with a private constructor
  (Effective Java, "use interfaces only to define types": no constant interfaces). Constants are
  `UPPER_SNAKE_CASE` `static final String` (Google Java Style), so they can be used in annotation attributes such
  as `@NotBlank(message = BookingTexts.DATE_REQUIRED)`.
- Texts with values are typed static methods that return the text and keep `String.formatted` (or `"%s"`
  templates) inside: `public static String cancelled(String bookingCode)`. Write `%%` for a per cent sign.
- When a domain class needs a text and the domain must not depend on the application layer, keep that feature's
  holder in its domain package.
- `messages.properties` with a `MessageSource` is the framework's way when a second language is planned (Spring
  Boot reads bundles as UTF-8 by default); for a single-language app constants are checked by the compiler and
  easier to follow. Mind `MessageFormat`'s quote and number-grouping rules if bundles are used.
- An enum with a text field fits a closed, keyed set (error codes, statuses shown to users).

## TypeScript / JavaScript (React, Vue, Node)

- One `as const` object per app or feature, e.g. `export const S = { save: 'Lưu', … } as const`; functions for
  texts with values: `bookingCancelled: (code: string) => \`Đã hủy đơn ${code}\``.
- With an i18n library already installed (i18next, react-intl, vue-i18n), use its message files and keys instead.
- Enum-like values as `as const` objects with a same-named type, declared once where the API is described.

## Dart / Flutter

- One `abstract final class AppStrings` (or per feature) with `static const String` fields and static methods for
  texts with values; or the project's `intl` / ARB files when localisation is set up.
- Dates, times and numbers through the project's formatter (`intl` patterns), never built by hand in a widget.

## Swift / Android

- iOS: `Localizable.strings` / String Catalogs with `String(localized:)`; Android: `res/values/strings.xml` with
  `getString(R.string.…)`. Do not hard-code text in views.

## Reuse rules that apply everywhere

- Search the repository before writing a helper; extend the existing one when it is close.
- A helper lives in the layer that owns the concept: domain rules in the domain, formatting in a shared
  formatter, UI pieces in the design system.
- Merge near-copies that must change together; keep two copies when they only look alike but mean different
  things (two features' status labels that happen to share a word).
- Reuse only along dependencies the project allows; do not add a dependency between modules just to share a
  string.
