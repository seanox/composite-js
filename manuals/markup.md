&#9665; [Expression Language](expression.md)
&nbsp;&nbsp;&nbsp;&nbsp; &#8801; [Table of Contents](README.md#language)
&nbsp;&nbsp;&nbsp;&nbsp; [Scripting](scripting.md) &#9655;
- - -

# Markup
Markup is the declarative layer of _composite-js_. Structure, runtime functions,
and the binding to the application modules are declared in HTML instead of being
programmed, based on attributes, the expression language, embedded scripting,
and options for customization.

## Contents Overview
- [Attributes](#attributes)
  - [composite](#composite)
  - [condition](#condition)
  - [events](#events)
  - [id](#id)
  - [import](#import)
  - [interval](#interval)
  - [iterate](#iterate)
  - [message](#message)
  - [output](#output)
  - [release](#release)
  - [render](#render)
  - [route](#route)
  - [validate](#validate)
- [Attribute Directives](#attribute-directives)
- [Expression Language](#expression-language)
- [Scripting](#scripting)
- [Customizing](#customizing)
  - [Tag](#tag)
  - [Selector](#selector)
  - [Interceptor](#interceptor)
  - [Static Attributes](#static-attributes)
- [Runtime Hardening](#runtime-hardening)

## Attributes
In _composite-js_, the declarative approach is implemented with attributes. They
can be used and combined in HTML elements starting with the &lt;body&gt; element.
Attribute values can use expressions where supported. Expressions are evaluated
during rendering; metadata and runtime instructions can have their own
initialization and value rules, described in the relevant attribute sections.

### composite
Marks an element in the markup as a [composite](composite.md#composite). A
composite requires an identifier, which together with the attribute forms the
composite ID.

```html
<article id="example" composite>
  ...
</article>
```

The resources of a composite (markup, CSS, JS) can be [outsourced](
    composite.md#resources) to the module directory based on the composite ID
and are loaded at runtime when the composite is used.

Composites are also the basis for [composite binding](
    composite-binding.md#composite-binding). It connects HTML elements in the
markup (view) with the corresponding application module. The view as
presentation and user interface for interactions remains decoupled from the
application module. Application modules provide the data, state and behavior
that are accessible to the view through composite binding. The application
module is provided by a [named application object](
    architecture.md#named-application-object) resolved from the composite ID;
[object publication](architecture.md#object-publication) can make that object
available. Binding links views and application modules bidirectionally based on
the composite IDs, so no manual wiring between HTML elements and application
module is required.

Details on the use of composites are described in the chapters [Composite](
    composite.md#composite) and [Composite Binding](
    composite-binding.md#composite-binding).

### condition
As a condition, the attribute specifies whether an element remains contained in
the DOM. Like [interval](#interval), it accepts either an explicit static text
value or one standalone expression, not a mixture of text and expressions. For
condition, the only static values are the case-sensitive literals `true` and
`false`. They always retain or exclude the element, respectively, and can be
used as temporary switches during development.

A standalone expression must explicitly return Boolean `true` to retain the
element; the string `"true"` and other truthy values do not satisfy a condition.
If the return value is different, the element is temporarily removed from the
DOM and can be reinserted later by refreshing the __parent element__ if the
expression returns Boolean `true`.

Outer whitespace is ignored: `condition="  true  "` and
`condition="  {{true}}  "` are valid. Mixed values such as
`condition="tr{{'ue'}}"`, multiple expressions and variable declarations are
invalid. Unsupported static values such as `True` or `1` are also invalid.
Invalid syntax is reported as `Invalid condition` through console output and
`Composer.EVENT_ERROR`.

```html
<article condition="{{example.visible}}">
  ...
</article>

<article condition="false">
  ...
</article>
```

When combined with the attribute [interval](#interval), it should be noted that
when the element is removed from the DOM, the associated timer is also
terminated. If the element is added back to the DOM with a later refresh, a new
timer starts, so it is not continued.

```html
<article interval="{{1000}}" condition="{{example.visible}}">
  ...
</article>
```

The use of the condition attribute in combination with embedded JavaScript is
possible as &lt;script&gt; element with the type `composite/javascript` as
composite script, because here the composer has control over the script
execution and not the browser.

```html
<script type="composite/javascript" condition="{{example.visible}}">
    ...
</script>
```

Details about using embedded JavaScript are described in chapter [Scripting](
    #scripting).

### events
Binds one or more [events](https://www.w3.org/TR/DOM-Level-3-Events) to an HTML
element. This allows for event-driven synchronization of HTML elements with the
corresponding properties of the application module, validation of synchronized
data (see [validate](#validate)) and event-driven control and refreshing of
other HTML elements (see [render](#render)).

As with all attributes, the expression language can be used here. However, the
value is read only once, when the HTML element is analysed for the first time,
and is then cached for composite binding. Later changes at runtime have no
effect.

```html
<span id="output1">{{#text1.value}}</span>
<input id="text1" type="text"
    events="input change" render="#output1"/>
```

The example synchronously refreshes the HTML element _output1_ with the events
_Input_ or _Change_ at the HTML element _text1_. The input value of _text1_ is
output synchronously with _output1_.

```javascript
const example = {
    validate(element, value) {
        return true;
    },
    text1: ""
};
```

```html
<form id="example" composite>
  <input id="text1" type="text"
      validate events="input change"/>
  <input type="submit" value="submit"
      validate events="click"/>
</form>
```

The example combines the attributes `events` and `validate`. The input value
from the composite field _text1_ is transferred to the property of the same name
in the application module only if the event _Input_ or _Change_ occurs.

### id
The ID (identifier) has a central role in _composite-js_. It is the basis for
[composite binding](composite-binding.md#composite-binding) and is used by
[routing](routing.md#routing) for [views](routing.md#view) in the [view flow](
    routing.md#view-flow) and as a destination for paths.

As with all attributes, the expression language can be used. However, due to
composite binding, the value is read only once, when the HTML element is
analysed for the first time, and is then cached. Later changes at runtime have
no effect.

### import
Sets the value or result of an expression as the content of the HTML element and
replaces its existing inner HTML. The behavior is similar to the [output](
    #output) attribute, except that the import is done once and the import
attribute is removed after rendering. DOM values such as `Document`,
`DocumentFragment`, `NodeList` and `Node` are inserted as DOM content. Other
values are inserted as text/markup. URLs (locators) with the `raw:`, `xml:` or
`xslt:` schemes and datasource locators are also supported.

The import attribute can be combined with the condition attribute and will then
only be executed if the condition is `true`.

```javascript
const example = {
    publishImg() {
        const img = document.createElement("img");
        img.src = "https://raw.githubusercontent.com/seanox/composite-js/master/test/resources/smile.png";
        return img;
    }
};

expose(example, "example");
```

```html
<article import="{{example.publishImg()}}">
  loading image...
</article>
```

Example of importing a resource below the application context path using the
HTTP method GET.

```html
<article import="raw://resources/import_c.htmlx">
  loading resource...
</article>
```

Example of importing via DataSource-URL. If only one URL is specified, the URI
for data and transformation are derived from it. 

```html
<article import="xml://example/content">
  loading resource...
</article>

<article import="xml://example/content?count(//item)">
    loading resource...
</article>
```

Example of importing a DataSource-URL with a specific data URL (locator) and
transformation URL. As a value, the data URL (locator of the XML file) and the
transformation URL (locator of the XSLT template) are specified, separated by
` + `. Reserved characters in either locator can be percent-encoded.

```html
<article import="xml://example/data + xslt://example/style">
  loading resource...
</article>

<article import="xml://example/data + xslt">
    loading resource...
</article>
```

If only _xslt_ is specified without a locator, a corresponding XSLT locator is
derived from the name of the XML locator and used for the transformation.

When inserting content from the datasource, the type of JavaScript blocks is
automatically changed to `composite/javascript` and only executed by the
composite. This results in JavaScript being executed depending on the enclosing
condition attribute.

### interval
Activates an interval-controlled refresh of the HTML element without the need to
actively trigger the refresh. The interval uses the inner HTML as a template
from which updated content is generated and inserted with each interval cycle.
Like [condition](#condition), the attribute accepts either an explicit static
text value or one standalone expression, not a mixture of text and expressions.
The value specifies milliseconds as a non-negative integer. Static values must
contain only decimal digits. A standalone value expression is evaluated once
when its timer starts; its result must contain one or more decimal digits when
converted to text. Numeric results and digit-only strings are supported.

Outer whitespace is ignored: `interval="  1300  "` and
`interval="  {{1000 +300}}  "` are valid. Mixed values such as
`interval="1{{300}}"`, multiple expressions and variable declarations are
invalid. Negative or fractional values, units such as `1300ms`, and empty
expression results are also invalid. Invalid values are reported as
`Invalid interval` through console output and `Composer.EVENT_ERROR`, and no
timer is started. An empty static value does not activate an interval.

Processing is asynchronous but not parallel. Processing will start after the
specified time when a previously started JavaScript procedure has finished.
Therefore, the interval should be understood as timely but not exact. The
interval starts refreshing automatically and ends when:
- the element no longer exists in the DOM
- the condition attribute is used that is not true

```html
<span interval="1000">
  ...
</span>

<span interval="{{1000 +500}}">
  ...
</span>
```

The interval attribute can be used for HTML elements and complex HTML
constructs. For example, the &lt;span&gt; element is updated every 1000ms. An
active interval reacts dynamically to DOM changes. It starts automatically when
the HTML element is added to the DOM and ends when it is removed from the DOM.
This makes the interval attribute controllable in combination with the condition
attribute.

```html
<span interval="1000" condition="{{example.isVisible()}}">
  ...
</span>
```

For example, interval and a variable expression can implement a permanent
counter.

```html
{{counter:0}}
<p interval="1000">
  {{counter:parseInt(counter) +1}}
  {{counter}}
</p>
```

It is also possible to use the interval attribute in combination with embedded
JavaScript as a composite script.

```html
<script type="composite/javascript" interval="1000">
    ...
</script>
```

### iterate
Iterative output accepts collections, numeric ranges and individual values. If
an HTML element is declared as iterative, the inner HTML is used as a template
from which updated content is generated and inserted as inner HTML with each
render cycle. The attribute value expects a [variable declaration](
    expression.md#declarations). It creates a metadata object that allows access
to the iteration in the template. The variable expression
`iterate="{{tempA:example.list}}"` creates the metadata object
`tempA = {item, index, data}`.

`iterate` supports arrays, other iterables (such as strings and Sets),
array-like values and XPath node iterators. Empty collections produce no
iterations.

Non-null values that are neither collections nor numbers are treated as an array
containing exactly that value. For example, a single object produces one
iteration over the object, not its properties. Both `true` and `false` produce
one iteration. `null` and `undefined` produce no iterations and clear any
previous output.

For a single value, `item` retains the original value, `index` is `0`, and `data`
is the generated one-element array. For collections and numeric ranges, `data`
is the converted or generated array. The metadata properties are read-only.

```javascript
const example = {
    seasons: ["Spring", "Summer", "Autumn", "Winter"]
};
```

```html
<select iterate="{{seasons:example.seasons}}">
  <option value="{{seasons.index}}">
    {{seasons.item}}
  </option>
</select>
```

An individual object can use the same template without first wrapping it in an
array:

```html
<p iterate="{{person:({name: 'Anna'})}}">
  {{person.item.name}}
</p>
```

If the value for an iterator is a positive number, a list of values from 0 to
(number -1) is used. If the value is negative, a list of values from (number +1)
up to 0 is used. `0` and `NaN` produce no iterations.

> [!NOTE]
> Errors returned by the expression and errors during collection conversion
> are reported through the Composer error handling; they are not converted to
> single items.

### message
Message is an optional part of [Validation](#validate) and is used for text and
error output in case of an unconfirmed validation. This requires a combination
with the attributes [validate](#validate) and [events](#events). 

```html
<form id="example" composite>
  <input id="email" type="text" placeholder="email address"
      pattern="^\w+([\w\.\-]*\w)*@\w+([\w\.\-]*\w{2,})$"
      validate message="Valid e-mail address required"
      events="input change" render="#example"/>
  <input type="submit" value="submit" validate events="click"/>
</form>
```

For a localized message, use
`message="{{Messages['example.email.validation.message']}}"` with a
[resource bundle](message.md).

Literal messages and expressions without an explicit target only supply the
native browser message; they do not assign `element.message`. An exclusive
[property expression](expression.md#properties) additionally writes the message
to the exact, case-sensitive element property:

```html
<input validate message="{{fault:Messages['example.email.validation.message']}}"
    events="input change"/>
```

This writes to `element.fault`, not to a DOM attribute. Message output occurs
during validation, not rendering. See [Validation](#validate) for message
priority, value conversion, property resets, error behavior and migration from
the former attribute redirection.

### output
Sets for the HTML element the value or result of its expression as inner HTML.
The behavior is similar to the [import](#import) attribute, except that the
output is updated with each render cycle. It supports the same values and the
same combination with the condition attribute.

The following examples use the application module from [import](#import) and a
DataSource locator:

```html
<article output="{{example.publishImg()}}">
  loading image...
</article>

<article output="xml://example/data + xslt://example/style">
  loading resource...
</article>
```

Raw resources, XPath queries, derived stylesheets and the handling of JavaScript
blocks follow the same rules as [import](#import).

### release
Inverse indicator that an HTML element was rendered. The composer removes this
attribute when an HTML element is rendered. This effect can be used for CSS to
show elements only in rendered state. A corresponding CSS rule is automatically
added to the HEAD when the page is loaded. 

```html
<span release>{{'Show me after rendering.'}}</span>
```

### render
The attribute requires the combination with the [events](#events) attribute.
Together they define which targets are refreshed by the composer with which
occurring events. The expected value is a CSS or query selector. Several targets
are declared as a comma-separated selector list.

```html
<input id="message" type="text"
    events="input change" render="#preview, #length"/>
<p id="preview">{{document.getElementById("message").value}}</p>
<p id="length">{{document.getElementById("message").value.length}}</p>
```

On each `input` or `change` event, both targets are refreshed to display the
current input value and its length. No application module is needed for this
example because the expressions read the input element directly.

### route
The route attribute marks a composite as a path-addressable destination in the
[view flow](routing.md#view-flow) and includes it in the path-based control of
visibility and in the internal permission concept of [routing](
    routing.md#routing), which uses such composites as [views](routing.md#view).
The attribute can be used in the &lt;body&gt; element and otherwise only in
combination with the attribute composite.

```html
<article id="example" composite route>
  ...
</article>
```

> [!NOTE]
> The attribute route is not a core attribute of the composite. It is added as a
> custom attribute by the [routing](routing.md#view) and is listed here for
> completeness.

[Learn more](routing.md#view)

### validate
The attribute `validate` requires the attribute `events`. Together they define
and control synchronization between the markup of a composite and the
corresponding application module. A property with the same name must exist in
the application module as the synchronization target.

Validation works in two steps and starts with standard HTML5 validation. If this
does not detect deviations from the expected result or no HTML5 validation is
specified, the validation of the application module is used. This requires a
corresponding `validate(element, value)` method and an element
embedded in a composite.

In strict mode, validation directly affects synchronization and the browser
default action:

__`true`__  
Validation passes and no error is shown. If possible, the value is synchronized
and the browser's default action is allowed.

__`undefined` or no return value__  
Validation fails and the [`message`](#message) attribute is used if provided.
The value is not synchronized, but the browser's default action is allowed.

__other return values__  
Any other return value fails validation and blocks the browser's default action.
In strict mode, it also prevents synchronization. A non-blank string is trimmed
and used as the error message; an empty or whitespace-only string falls back to
the [`message`](#message) attribute. Other values use that attribute if
provided.

By default, synchronization and the event handler proceed only when validation
returns `true`. With `validate="optional"`, they can proceed despite a failed
validation.

```html
<form id="example" composite>
  <input id="text1" type="text" placeholder="e-mail address"
      validate="optional" events="input change" render="#example"/>
  example.text1: {{example.text1}}
  <input type="submit" value="submit" validate events="click"/>
</form>
```

During validation, the composer sets the browser message with
`setCustomValidity()` on elements that support this method. An exclusive
property expression in [`message`](#message) also assigns the selected message
value to the named element property. The targets `null:` and `undefined:` skip
this property assignment and the property reset.

The element property receives the expression result with its original type; the
browser message receives its string conversion. An `undefined` result sets the
browser text to `"undefined"` and resets the tracked message property.
Successful validation clears the custom browser message and also resets the
tracked property. The reset assigns the default from a fresh element with the
same tag and namespace, provided the property is assignable. For a custom
property without a native default, this value is `undefined` and the property
remains present. The composer tracks properties assigned by this message output;
tracking ends after the reset. See [property expressions](
    expression.md#properties) for the reset rules.

A non-blank string returned by `validate()` supplies both the browser message
and the mapped property value; the fallback expression is skipped. Returned
strings are processed as message text, including `{{...}}`. Expression
evaluation errors are logged and used as result values. Property assignment and
reset errors propagate through the validation caller or event error path and
abort the current validation call. Changes already made are retained.

Custom validation error output is implemented by the application, either
centrally or for individual input elements.

```css
input[type='text']:valid {
    background:#EEFFEE;
    border-color:#77AA77;
}
input[type='text']:invalid {
    background:#FFEEEE;
    border-color:#AA7777;
}
```

```javascript
const example = {
    validate(element, value) {
        const PATTERN_EMAIL_SIMPLE = /^\w+([\w\.\-]*\w)*@\w+([\w\.\-]*\w{2,})$/;
        const test = PATTERN_EMAIL_SIMPLE.test(value);
        return test || ("Invalid " + element.getAttribute("placeholder"));
    },
    text1: ""
};
```

```html
<form id="example" composite>
  <input id="text1" type="text" placeholder="e-mail address"
      validate message="{{fault:'Wrong e-mail address'}}"
      events="input change" render="#example"/>
  <span>{{document.querySelector('#example input').fault || ''}}</span>
  example.text1: {{example.text1}}
  <input type="submit" value="submit" validate events="click"/>
</form>
```

In this example, the input field expects an e-mail address. The value is checked
continuously during the input and in case of an invalid value an error message
is written into the property `fault`. Successful validation resets that property
as described above. The text expression displays it on the next render; CSS
uses native validation pseudo-classes. Applications that need a custom attribute
must set it explicitly through an attribute binding or application logic. Below
the input field is the control output of the corresponding property in the
application module. That model property is only synchronized if the validate
method returns the value `true`.

## Attribute Directives
Expressions are resolved by the composer during rendering, after the page has
been loaded and initially displayed by the browser. The browser may interpret
attributes such as `src` on an &lt;img&gt; element before their expressions are
resolved. Attribute directives defer setting these target attributes until
rendering.

An attribute directive acts as a template for a target attribute. The composer
resolves the expression and removes the template attribute. A defined value
sets the target attribute; `undefined` removes it. The expression remains
available for later render cycles, so the target attribute can be set again
when the expression returns a value. The target follows the dynamic attribute
value rules described in [Expression Language](#expression-language).

```html
<img [src]="{{image.url}}">
<img [src]="images/logo.png">
<img [src]="">
```

Names must be fully bracketed, without whitespace or nested brackets. The target
attribute name is always lowercase. Literal and empty directive values,
including `[disabled]` without a value, are consumed once and set as native
attributes without an explicit property assignment. Native browser reflection
still applies.

Expressions can also explicitly name the element property independently of the
attribute name:

```html
<input [tabindex]="{{tabIndex: tabOrder}}">
```

The [property expression](expression.md#properties) `{{tabIndex: tabOrder}}`
assigns the result to `element.tabIndex` as well as the `tabindex` attribute.

## Expression Language
The expression language can be used in text nodes and HTML attribute values;
the contents of &lt;script&gt; and &lt;style&gt; elements are excluded. HTML
attributes do not require a separate allowlist, but runtime instructions and
initial metadata have their own rules. Text-node expressions produce text, not
HTML. Use `output` or `import` when markup or DOM content is intended. For
dynamic attribute values and errors, see [Expression Language](
    expression.md#expressions).

```html
<article title="{{example.title}}">
  {{'Hello World!'}}
  ...
</article>
```

Details about syntax and usage are described in chapter [Expression Language](
    expression.md).

## Scripting
Markup for rendering supports the additional script type `composite/javascript`.
The browser does not recognize it as `text/javascript` and does not execute it
directly, so the composer controls the execution and can combine it with
declarative attributes such as `condition` and `interval`.

```html
<script type="composite/javascript">
    ...
</script>
```

Details about the runtime behavior and about composite script including modules
are described in chapter [Scripting](scripting.md#scripting).

## Customizing

### Tag
Custom HTML elements (tags) can take over the complete rendering on their own
responsibility. They are implemented as a callback that is executed before the
standard rendering, and its return value decides who remains responsible for the
element: only the return value `false` (not void, not empty) ends the rendering,
so that the callback alone is responsible. With any other return value, the
composer continues with its standard functions.

```javascript
Composer.customize("foo", function(element) {
    ...
});
```

```html
<article>
  <foo/>
</article>
```

### Selector
Selectors work similarly to custom tags. Unlike custom tags, selectors use a CSS
selector to recognize elements. This selector must address the element from the
parent element. Different selectors with different functions can affect one
element.

Selectors are iterated in order of registration and their callback methods are
executed before the standard rendering. As with custom tags, the return value
decides who remains responsible for the element: only the return value `false`
(not void, not empty) ends the iteration over the remaining selectors and the
rendering, so that the callback alone is responsible. With any other return
value, the iteration continues and the composer finally applies its standard
functions.

```javascript
Composer.customize("a:not([href])", function(element) {
    ...
});

Composer.customize("a.foo", function(element) {
    ...
});
```

```html
<article>
  <a class="foo"></a>
</article>
```

### Interceptor
Interceptors customize rendering by manipulating elements before rendering. They
can change attributes and/or markup before the composer processes them. An
interceptor has no effect on the rendering implementation.

```javascript
Composer.customize(function(element) {
    ...
});
```

### Static Attributes
Static attributes are part of [Runtime Hardening](#runtime-hardening). At
runtime, changes to these attributes are reverted and removed attributes are
restored asynchronously.

Each attribute must be registered individually, using an explicit attribute
selector of the form `[name]` and a primitive Symbol. Registration is possible
at any time during runtime. Registered names are collected cumulatively and
apply globally. Unsupported keys produce `console.warn(...)` and are ignored.
Keys of the required form containing an invalid DOM attribute name throw an
error.

```javascript
Composer.customize("[action]", Symbol());
```

Registrations cannot be removed or replaced. Composer control attributes are
excluded.

## Runtime Hardening
Seanox composite-js hardens the markup against manipulation at runtime. On the
one hand, hidden markup with a condition is physically removed from the DOM and
on the other hand, the composer observes manipulations of attributes at runtime.
The MutationObserver asynchronously restores static attributes after changes
or deletion. If a captured attribute was absent, a subsequently added attribute
is removed instead of being restored as a `"null"` value.

> [!NOTE]
> Runtime hardening is not a security feature. Manipulations are reverted
> afterwards and only for composite-internal and static attributes. It does not
> protect against manipulation with full access to the runtime.

Static attributes are registered through [customizing](#static-attributes).
Independent modules can add requirements without replacing other modules'
registrations:

```javascript
["action", "name", "src", "type"].forEach(name =>
    Composer.customize("[" + name + "]", Symbol()));
Composer.customize("[required]", Symbol());
Composer.customize("[method]", Symbol());
```

```html
<form method="POST" action="/service">
  <input type="text" name="user"/>
  <input type="password" name="password"/>
  <input type="submit"/>
</form>
```

Registration synchronously captures the current DOM value or absence on
already rendered elements, without evaluating expressions or triggering
rendering. Duplicate registrations do not perform another capture. For newly
rendered elements, references are captured after initial attribute rendering,
including expression evaluation.

Pending MutationObserver records do not supply earlier registration values.
For example, on an already rendered element whose `title` is not yet static:

```javascript
element.setAttribute("title", "B");
Composer.customize("[title]", Symbol()); // Captures B synchronously.
element.setAttribute("title", "C");     // Subsequently restored to B.
```

If `title` already has reference `"A"`, repeating its registration after
writing `"B"` keeps `"A"`. Moving a rendered element retains its references;
an element removed and later rendered anew receives fresh references.

Expressions and their renderer metadata remain available for regular renders.
An expression can write a new attribute value, but while the attribute is
static, the observer restores the captured reference afterwards. Renderer
writes and application writes are treated alike; neither updates the
reference. Built-in rules for `id`, `composite` and other Composer controls
remain independent of these additional registrations.



- - -
&#9665; [Expression Language](expression.md)
&nbsp;&nbsp;&nbsp;&nbsp; &#8801; [Table of Contents](README.md#language)
&nbsp;&nbsp;&nbsp;&nbsp; [Scripting](scripting.md) &#9655;
