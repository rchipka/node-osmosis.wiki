Osmosis depends on [libxmljs](https://github.com/polotek/libxmljs) for parsing documents and finding elements, however libxmljs only supports XPath selectors. In order for Osmosis to support both CSS and XPath selectors, it has to convert CSS selectors into XPath selectors. XPath selectors have much more functionality than CSS selectors, however they aren't nearly as simple to use. Therefore, converting CSS selectors to XPath is beneficial because it allows Osmosis to supplement CSS selectors as well as support CSS selectors with XPath expressions in them.

##CSS helpers

These CSS helper selectors are provided to simplify complex CSS expressions and to add jQuery-like functionality.

####:contains(string)

Select elements whose contents contain `string`

####:starts-with(string)

Select elements whose contents start with `string`

####:ends-with(string)

Select elements whose contents end with `string`

####:first

Select first element  (shortcut for `:first-of-type`)

####:first(n), :limit(n)

Select first `n` elements

####:last

Select last element (shortcut for `:last-of-type`)

####:last(n)

Select last `n` elements

####:even

Select even elements

####:odd

Select odd elements

####:skip(n), skip-first(n)

Skip first `n` elements

####:skip-last(n)

Skip last `n` elements

####:range(n1, n2)

Select `n1` through `n2` elements inclusive

####.exampleSelector[n]

Select `n`th element (shortcut for `:nth-of-type`)

####@attribute

Select `attribute`