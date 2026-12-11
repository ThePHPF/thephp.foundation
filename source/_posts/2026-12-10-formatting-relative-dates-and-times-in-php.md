---
title: "“Yesterday” in Any Language? Formatting Relative Dates and Times in PHP 8.7"
description: "How to use IntlRelativeDateTimeFormatter to display relative dates and times in a user's locale."
layout: post
tags:
    - stories
author:
  - weilin-du
published_at: 10 December 2026
---

Every application with a notification feed ends up writing relative date/time logic. What is it? Look around you. Suppose today is 10 December. Someone sent you a message on 9 December. Your messaging app might show "yesterday" beside the message. If that message was sent on 2 December, it will demonstrate "last week" instead. The same logic goes for months and years.

Well, strings that represent a relative date/time are useful. But isn't that easy to implement (i.e. within 100 lines of code)? You see, English is not the only language in the world, and not every language is as easy to use as English when it comes to date/time.

It's common to say we hope our website can support every locale in the world. If you have no idea how hard it is to print relative date/time strings in every locale, I will show you some examples.

In English, "1 week ago" uses the singular, and every other whole number uses "weeks". Russian uses three forms of неделя ("week") in the same phrase. 21 takes the same form as 1, while 11 takes the same form as 5. The rule depends on the last digit and on whether the number ends in 11–14. [Unicode CLDR plural rules for Russian](https://www.unicode.org/cldr/charts/49/supplemental/language_plural_rules.html#ru)

Some offsets have their own words in different locales. In English we only have "yesterday" for the day before today, and we use "2 days ago" to express the day before yesterday, while in Simplified Chinese we have "前天" as a specific word just like yesterday instead of "2 days ago". [Unicode CLDR relative-day data for Simplified Chinese](https://unicode.org/cldr/charts/49/summary/zh.html#1d45310cbcf1b2e5)

Word order varies. English puts "ago" at the end of "3 minutes ago". French starts with "il y a" in "il y a 3 minutes". In Simplified Chinese, the phrase `3分钟前` is written without spaces.

Also you might consider the output width. In English, we use "In 3 d" as a shorter way to express "In 3 days". We also have "s" (seconds), "min" (minutes), "h" (hours), "w" (weeks), "m" (months), "y" (years), etc. And as you might wonder, yes, these vary a lot with different locales.

Enough for language classes. So, here I am going to introduce this new class I recently added to the `intl` extension in PHP 8.7: [IntlRelativeDateTimeFormatter](https://wiki.php.net/rfc/reldateformatter), which exposes ICU's [RelativeDateTimeFormatter](https://unicode-org.github.io/icu-docs/apidoc/released/icu4c/classicu_1_1RelativeDateTimeFormatter.html) to PHP user-land.

# API overview

A relative date/time contains two parts, the unit and the offset. For the offset, we use a positive number to indicate the future, a negative number to indicate the past, and a zero for the present. For "2 days ago", the unit is "day" and the offset is "-2".

The formatter supports the following units.

```php
enum IntlRelativeDateTimeFormatterUnit
{
    case Year;
    case Quarter;
    case Month;
    case Week;
    case Day;
    case Hour;
    case Minute;
    case Second;
    case Sunday;
    case Monday;
    case Tuesday;
    case Wednesday;
    case Thursday;
    case Friday;
    case Saturday;
}
```

Given this, here's how to format days, weeks and named weekdays.

```php
<?php

$formatter = new IntlRelativeDateTimeFormatter('en_US');

echo $formatter->format(-1, IntlRelativeDateTimeFormatterUnit::Day), "\n";      // yesterday
echo $formatter->format(2, IntlRelativeDateTimeFormatterUnit::Week), "\n";      // in 2 weeks
echo $formatter->format(-1, IntlRelativeDateTimeFormatterUnit::Sunday), "\n";   // last Sunday
```

Interesting, isn't it?

A notification from two days ago can use the same offset and unit for each reader's locale.

```php
<?php

foreach (['en_US', 'fr_FR', 'zh_CN'] as $locale) {
    $formatter = new IntlRelativeDateTimeFormatter($locale);
    echo $locale, ': ', $formatter->format(-2, IntlRelativeDateTimeFormatterUnit::Day), "\n";
}

// en_US: 2 days ago
// fr_FR: avant-hier
// zh_CN: 前天
```

The class has a constructor, three formatting methods and two error-reporting methods. The RFC also adds three enums.

```php
<?php

enum IntlRelativeDateTimeFormatterStyle
{
    case Long;
    case Short;
    case Narrow;
}

enum IntlRelativeDateTimeFormatterCapitalization
{
    case None;
    case MiddleOfSentence;
    case BeginningOfSentence;
    case UiListAndMenu;
    case Standalone;
}

enum IntlRelativeDateTimeFormatterUnit
{
    case Year;
    case Quarter;
    case Month;
    case Week;
    case Day;
    case Hour;
    case Minute;
    case Second;
    case Sunday;
    case Monday;
    case Tuesday;
    case Wednesday;
    case Thursday;
    case Friday;
    case Saturday;
}

/**
 * @not-serializable
 * @strict-properties
 */
final class IntlRelativeDateTimeFormatter
{
    public function __construct(
        ?string $locale = null,
        IntlRelativeDateTimeFormatterStyle $style = IntlRelativeDateTimeFormatterStyle::Long,
        IntlRelativeDateTimeFormatterCapitalization $capitalizationContext = IntlRelativeDateTimeFormatterCapitalization::None,
        ?NumberFormatter $numberFormatter = null,
    ) {}

    public function format(int|float $offset, IntlRelativeDateTimeFormatterUnit $unit): string|false {}

    public function formatNumeric(int|float $offset, IntlRelativeDateTimeFormatterUnit $unit): string|false {}

    public function combineDateAndTime(string $relativeDate, string $time): string|false {}

    public function getErrorCode(): int {}

    public function getErrorMessage(): string {}
}
```

## Constructor

The constructor creates an ICU RelativeDateTimeFormatter instance.

```php
    public function __construct(
        ?string $locale = null,
        IntlRelativeDateTimeFormatterStyle $style = IntlRelativeDateTimeFormatterStyle::Long,
        IntlRelativeDateTimeFormatterCapitalization $capitalizationContext = IntlRelativeDateTimeFormatterCapitalization::None,
        ?NumberFormatter $numberFormatter = null,
    ) {}
```

`$locale` accepts a locale identifier. Pass `null` to use the default `intl` locale.

`$style` controls the output width and can be one of the three `IntlRelativeDateTimeFormatterStyle` enum cases:

- IntlRelativeDateTimeFormatterStyle::Long, for example "in 3 days"
- IntlRelativeDateTimeFormatterStyle::Short, for example "in 3 days" or "in 3 d" depending on locale data
- IntlRelativeDateTimeFormatterStyle::Narrow, the shortest locale-specific form

For a compact label in a notification feed, try the narrow style.

```php
<?php

$formatter = new IntlRelativeDateTimeFormatter(
    'en_US',
    style: IntlRelativeDateTimeFormatterStyle::Narrow,
);

echo $formatter->format(-3, IntlRelativeDateTimeFormatterUnit::Week), "\n";  // 3w ago
```

`$capitalizationContext` tells `IntlRelativeDateTimeFormatter` where the formatted phrase will appear. In English, you might use yesterday in "We uploaded the file yesterday" and Yesterday at the beginning of a sentence. The parameter accepts an `IntlRelativeDateTimeFormatterCapitalization` enum case and defaults to `None`.

- IntlRelativeDateTimeFormatterCapitalization::None, the default, gives in 2 weeks.
- IntlRelativeDateTimeFormatterCapitalization::MiddleOfSentence gives in 2 weeks, as in “The update ships in 2 weeks.”
- IntlRelativeDateTimeFormatterCapitalization::BeginningOfSentence gives In 2 weeks, as in “In 2 weeks, the update ships.”
- IntlRelativeDateTimeFormatterCapitalization::UiListAndMenu gives in 2 weeks as a list or menu item.
- IntlRelativeDateTimeFormatterCapitalization::Standalone gives in 2 weeks as a label on its own.

The optional `$numberFormatter` parameter takes a [NumberFormatter](https://www.php.net/manual/en/class.numberformatter.php) that controls how the offset is displayed, including decimal places and rounding. For example:

```php
<?php

$numberFormatter = new NumberFormatter('en_US', NumberFormatter::DECIMAL);
$formatter = new IntlRelativeDateTimeFormatter(
    'en_US',
    numberFormatter: $numberFormatter,
);

echo $formatter->formatNumeric(1.5, IntlRelativeDateTimeFormatterUnit::Hour), "\n";  // in 1.5 hours

$numberFormatter->setAttribute(NumberFormatter::FRACTION_DIGITS, 2);

echo $formatter->formatNumeric(1.5, IntlRelativeDateTimeFormatterUnit::Hour), "\n";  // in 1.50 hours

echo $formatter->format(3, IntlRelativeDateTimeFormatterUnit::Day), "\n";            // in 3.00 days
```

## format()

```php
public function format(int|float $offset, IntlRelativeDateTimeFormatterUnit $unit): string|false
```

Formats `$offset` and `$unit` using a text form when one is available in the locale.

Examples for `en_US`:

```php
<?php

$formatter = new IntlRelativeDateTimeFormatter('en_US');

echo $formatter->format(-1, IntlRelativeDateTimeFormatterUnit::Day), "\n";     // yesterday
echo $formatter->format(0, IntlRelativeDateTimeFormatterUnit::Day), "\n";      // today
echo $formatter->format(1, IntlRelativeDateTimeFormatterUnit::Day), "\n";      // tomorrow
echo $formatter->format(-1, IntlRelativeDateTimeFormatterUnit::Week), "\n";    // last week
echo $formatter->format(2, IntlRelativeDateTimeFormatterUnit::Week), "\n";     // in 2 weeks
echo $formatter->format(-1, IntlRelativeDateTimeFormatterUnit::Sunday), "\n";  // last Sunday
```

## formatNumeric()

```php
public function formatNumeric(int|float $offset, IntlRelativeDateTimeFormatterUnit $unit): string|false
```

Formats `$offset` and `$unit` using a numeric form. Unlike `format()`, this method does not use special text forms such as “yesterday”, “today”, and “tomorrow”. Instead, it provides "1 day ago", "in 0 days" and "in 1 day".

```php
<?php

$formatter = new IntlRelativeDateTimeFormatter('en_US');

echo $formatter->formatNumeric(-1, IntlRelativeDateTimeFormatterUnit::Day), "\n";    // 1 day ago
echo $formatter->formatNumeric(1, IntlRelativeDateTimeFormatterUnit::Day), "\n";     // in 1 day
echo $formatter->formatNumeric(1.5, IntlRelativeDateTimeFormatterUnit::Hour), "\n";  // in 1.5 hours
```

As you might imagine, there are some edge cases when it comes to a zero offset.

```php
$formatter = new IntlRelativeDateTimeFormatter('en_US');
$day = IntlRelativeDateTimeFormatterUnit::Day;

$formatter->formatNumeric(0, $day);    // "in 0 days"
$formatter->formatNumeric(-0.0, $day); // "0 days ago"
$formatter->format(0, $day);           // "today"
```

## combineDateAndTime()

```php
public function combineDateAndTime(string $relativeDate, string $time): string|false
```

Combines an already formatted relative date string and an already formatted time string using the locale's date-time separator.

```php
<?php

$formatter = new IntlRelativeDateTimeFormatter('en_US');

$relativeDate = $formatter->format(-1, IntlRelativeDateTimeFormatterUnit::Day);

echo $formatter->combineDateAndTime($relativeDate, '3:45 PM'), "\n";    // yesterday, 3:45 PM
```

## Error Handling

The class follows the existing `ext/intl` error handling conventions for ICU operations, with PHP's normal type checking for enum parameters:

- Formatting and string-combination methods reset the global intl error and the object's error before the ICU operation.
- ICU formatting or conversion failures set both the object error and the global intl error.
- `getErrorCode()` and `getErrorMessage()` expose the object's last error.
- Methods return `false` on ICU formatting or conversion failure.
- Passing an integer, a string, or a case of the wrong enum type for `$style`, `$capitalizationContext`, or `$unit` throws `TypeError`.

If `intl.use_exceptions` is enabled, ICU failures follow the existing `intl` exception behavior. Enum type errors always throw `TypeError`, independently of this setting.

# Conclusion

Internationalization (i18n) helps websites present dates and times in forms their readers recognize.

The `IntlRelativeDateTimeFormatter` RFC passed with 25 votes in favour, none against and no abstentions. The implementation was merged for PHP 8.7.

Go try it!
