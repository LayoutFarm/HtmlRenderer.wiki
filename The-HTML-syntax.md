from https://developers.whatwg.org/syntax.html#syntax (2015-04-24)

<div class="wrapper">
<header class="head">
<div class="logo">WHATWG</div>

<hgroup>
# [HTML: The Living Standard](/)

## A technical specification for Web developers

</hgroup>

<div id="search">
<div id="q-container" class="field-input-text-container"><input name="q" placeholder="Search. Press '/'" autocomplete="off" id="q" class="field-input-text" type="search"></div>

</div>

</header>

<section role="main">
<nav><button id="toc-toggle">In this section…</button>
1.  [<span class="secno">17 </span>The HTML syntax](syntax.html#syntax)
    1.  [<span class="secno">17.1 </span>Writing HTML documents](syntax.html#writing)
        1.  [<span class="secno">17.1.1 </span>The DOCTYPE](syntax.html#the-doctype)
        2.  [<span class="secno">17.1.2 </span>Elements](syntax.html#elements-0)
            1.  [<span class="secno">17.1.2.1 </span>Start tags](syntax.html#start-tags)
            2.  [<span class="secno">17.1.2.2 </span>End tags](syntax.html#end-tags)
            3.  [<span class="secno">17.1.2.3 </span>Attributes](syntax.html#attributes-0)
            4.  [<span class="secno">17.1.2.4 </span>Optional tags](syntax.html#optional-tags)
            5.  [<span class="secno">17.1.2.5 </span>Restrictions on content models](syntax.html#element-restrictions)
            6.  [<span class="secno">17.1.2.6 </span>Restrictions on the contents of raw text and escapable raw text elements](syntax.html#cdata-rcdata-restrictions)
        3.  [<span class="secno">17.1.3 </span>Text](syntax.html#text)
            1.  [<span class="secno">17.1.3.1 </span>Newlines](syntax.html#newlines)
        4.  [<span class="secno">17.1.4 </span>Character references](syntax.html#character-references)
        5.  [<span class="secno">17.1.5 </span>CDATA sections](syntax.html#cdata-sections)
        6.  [<span class="secno">17.1.6 </span>Comments](syntax.html#comments)

</nav>

## <span class="secno">17 </span><dfn>The HTML syntax</dfn>

This section only describes the rules for resources labeled with an [HTML MIME type](infrastructure.html#html-mime-type). Rules for XML resources are discussed in the section below entitled "[The XHTML syntax](the-xhtml-syntax.html#the-xhtml-syntax)".

### <span class="secno">17.1 </span>Writing HTML documents

Documents must consist of the following parts, in the given order:

1.  Optionally, a single U+FEFF BYTE ORDER MARK (BOM) character.
2.  Any number of [comments](#syntax-comments "syntax-comments") and [space characters](common-microsyntaxes.html#space-character "space
       character").
3.  A [DOCTYPE](#syntax-doctype "syntax-doctype").
4.  Any number of [comments](#syntax-comments "syntax-comments") and [space characters](common-microsyntaxes.html#space-character "space
       character").
5.  The root element, in the form of an `[html](semantics.html#the-html-element)` [element](#syntax-elements "syntax-elements").
6.  Any number of [comments](#syntax-comments "syntax-comments") and [space characters](common-microsyntaxes.html#space-character "space
       character").

The various types of content mentioned above are described in the next few sections.

In addition, there are some restrictions on how [character encoding declarations](semantics.html#character-encoding-declaration "character encoding
  declaration") are to be serialized, as discussed in the section on that topic.

<div class="note">
Space characters before the root `[html](semantics.html#the-html-element)` element, and space characters at the start of the `[html](semantics.html#the-html-element)` element and before the `[head](semantics.html#the-head-element)` element, will be dropped when the document is parsed; space characters _after_ the root `[html](semantics.html#the-html-element)` element will be parsed as if they were at the end of the `[body](sections.html#the-body-element)` element. Thus, space characters around the root element do not round-trip.

It is suggested that newlines be inserted after the DOCTYPE, after any comments that are before the root element, after the `[html](semantics.html#the-html-element)` element's start tag (if it is not [omitted](#syntax-tag-omission "syntax-tag-omission")), and after any comments that are inside the `[html](semantics.html#the-html-element)` element but before the `[head](semantics.html#the-head-element)` element.

</div>

Many strings in the HTML syntax (e.g. the names of elements and their attributes) are case-insensitive, but only for [uppercase ASCII letters](common-microsyntaxes.html#uppercase-ascii-letters) and [lowercase ASCII letters](common-microsyntaxes.html#lowercase-ascii-letters). For convenience, in this section this is just referred to as "case-insensitive".

#### <span class="secno">17.1.1 </span>The DOCTYPE

A <dfn title="syntax-doctype" id="syntax-doctype">DOCTYPE</dfn> is a required preamble.

DOCTYPEs are required for legacy reasons. When omitted, browsers tend to use a different rendering mode that is incompatible with some specifications. Including the DOCTYPE in a document ensures that the browser makes a best-effort attempt at following the relevant specifications.

A DOCTYPE must consist of the following components, in this order:

1.  A string that is an [ASCII case-insensitive](infrastructure.html#ascii-case-insensitive) match for the string "`<!DOCTYPE`".
2.  One or more [space characters](common-microsyntaxes.html#space-character "space character").
3.  A string that is an [ASCII case-insensitive](infrastructure.html#ascii-case-insensitive) match for the string "`html`".
4.  Optionally, a [DOCTYPE legacy string](#doctype-legacy-string) or an [obsolete permitted DOCTYPE string](#obsolete-permitted-doctype-string) (defined below).
5.  Zero or more [space characters](common-microsyntaxes.html#space-character "space character").
6.  A U+003E GREATER-THAN SIGN character (>).

In other words, `<!DOCTYPE html>`, case-insensitively.

* * *

For the purposes of HTML generators that cannot output HTML markup with the short DOCTYPE "`<!DOCTYPE html>`", a <dfn id="doctype-legacy-string">DOCTYPE legacy string</dfn> may be inserted into the DOCTYPE (in the position defined above). This string must consist of:

1.  One or more [space characters](common-microsyntaxes.html#space-character "space character").
2.  A string that is an [ASCII case-insensitive](infrastructure.html#ascii-case-insensitive) match for the string "`SYSTEM`".
3.  One or more [space characters](common-microsyntaxes.html#space-character "space character").
4.  A U+0022 QUOTATION MARK or U+0027 APOSTROPHE character (the _quote mark_).
5.  The literal string "`[about:legacy-compat](urls.html#about:legacy-compat)`".
6.  A matching U+0022 QUOTATION MARK or U+0027 APOSTROPHE character (i.e. the same character as in the earlier step labeled _quote mark_).

In other words, `<!DOCTYPE html SYSTEM "about:legacy-compat">` or `<!DOCTYPE html SYSTEM 'about:legacy-compat'>`, case-insensitively except for the part in single or double quotes.

The [DOCTYPE legacy string](#doctype-legacy-string) should not be used unless the document is generated from a system that cannot output the shorter string.

* * *

To help authors transition from HTML4 and XHTML1, an <dfn id="obsolete-permitted-doctype-string">obsolete permitted DOCTYPE string</dfn> can be inserted into the DOCTYPE (in the position defined above). This string must consist of:

1.  One or more [space characters](common-microsyntaxes.html#space-character "space character").
2.  A string that is an [ASCII case-insensitive](infrastructure.html#ascii-case-insensitive) match for the string "`PUBLIC`".
3.  One or more [space characters](common-microsyntaxes.html#space-character "space character").
4.  A U+0022 QUOTATION MARK or U+0027 APOSTROPHE character (the _first quote mark_).
5.  The string from one of the cells in the first column of the table below. The row to which this cell belongs is the _selected row_.
6.  A matching U+0022 QUOTATION MARK or U+0027 APOSTROPHE character (i.e. the same character as in the earlier step labeled _first quote mark_).
7.  If the cell in the second column of the _selected row_ is not blank, one or more [space characters](common-microsyntaxes.html#space-character "space character").
8.  If the cell in the second column of the _selected row_ is not blank, a U+0022 QUOTATION MARK or U+0027 APOSTROPHE character (the _third quote mark_).
9.  If the cell in the second column of the _selected row_ is not blank, the string from the cell in the second column of the _selected row_.
10.  If the cell in the second column of the _selected row_ is not blank, a matching U+0022 QUOTATION MARK or U+0027 APOSTROPHE character (i.e. the same character as in the earlier step labeled _third quote mark_).

<table><caption>Allowed values for public and system identifiers in an [obsolete permitted DOCTYPE string](#obsolete-permitted-doctype-string).</caption>
<thead>
<tr>
<th>Public identifier</th>

<th>System identifier</th>

</tr>

</thead>

<tbody>
<tr>
<td>`-//W3C//DTD HTML 4.0//EN`</td>

</tr>

<tr>
<td>`-//W3C//DTD HTML 4.0//EN`</td>

<td>`http://www.w3.org/TR/REC-html40/strict.dtd`</td>

</tr>

<tr>
<td>`-//W3C//DTD HTML 4.01//EN`</td>

</tr>

<tr>
<td>`-//W3C//DTD HTML 4.01//EN`</td>

<td>`http://www.w3.org/TR/html4/strict.dtd`</td>

</tr>

<tr>
<td>`-//W3C//DTD XHTML 1.0 Strict//EN`</td>

<td>`http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd`</td>

</tr>

<tr>
<td>`-//W3C//DTD XHTML 1.1//EN`</td>

<td>`http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd`</td>

</tr>

</tbody>

</table>

A [DOCTYPE](#syntax-doctype "syntax-doctype") containing an [obsolete permitted DOCTYPE string](#obsolete-permitted-doctype-string) is an <dfn id="obsolete-permitted-doctype">obsolete permitted DOCTYPE</dfn>. Authors should not use [obsolete permitted DOCTYPEs](#obsolete-permitted-doctype "obsolete permitted DOCTYPE"), as they are unnecessarily long.

#### <span class="secno">17.1.2 </span>Elements

There are five different kinds of <dfn title="syntax-elements" id="syntax-elements">elements</dfn>: [void elements](#void-elements), [raw text elements](#raw-text-elements), [escapable raw text elements](#escapable-raw-text-elements), [foreign elements](#foreign-elements), and [normal elements](#normal-elements).

<dl>
<dt><dfn id="void-elements">Void elements</dfn></dt>

<dd>`[area](the-map-element.html#the-area-element)`, `[base](semantics.html#the-base-element)`, `[br](text-level-semantics.html#the-br-element)`, `[col](tabular-data.html#the-col-element)`, `[embed](the-iframe-element.html#the-embed-element)`, `[hr](grouping-content.html#the-hr-element)`, `[img](edits.html#the-img-element)`, `[input](the-input-element.html#the-input-element)`, `[keygen](the-button-element.html#the-keygen-element)`, `[link](semantics.html#the-link-element)`, `[menuitem](interactive-elements.html#the-menuitem-element)`, `[meta](semantics.html#the-meta-element)`, `[param](the-iframe-element.html#the-param-element)`, `[source](the-video-element.html#the-source-element)`, `[track](the-video-element.html#the-track-element)`, `[wbr](text-level-semantics.html#the-wbr-element)`</dd>

<dt><dfn id="raw-text-elements">Raw text elements</dfn></dt>

<dd>`[script](scripting-1.html#the-script-element)`, `[style](semantics.html#the-style-element)`</dd>

<dt><dfn id="escapable-raw-text-elements">escapable raw text elements</dfn></dt>

<dd>`[textarea](the-button-element.html#the-textarea-element)`, `[title](semantics.html#the-title-element)`</dd>

<dt><dfn id="foreign-elements">Foreign elements</dfn></dt>

<dd>Elements from the [MathML namespace](urls.html#mathml-namespace) and the [SVG namespace](urls.html#svg-namespace).</dd>

<dt><dfn id="normal-elements">Normal elements</dfn></dt>

<dd>All other allowed [HTML elements](infrastructure.html#html-elements) are normal elements.</dd>

</dl>

<dfn title="syntax-tags" id="syntax-tags">Tags</dfn> are used to delimit the start and end of elements in the markup. [Raw text](#raw-text-elements "raw text elements"), [escapable raw text](#escapable-raw-text-elements "escapable raw text
  elements"), and [normal](#normal-elements "normal elements") elements have a [start tag](#syntax-start-tag "syntax-start-tag") to indicate where they begin, and an [end tag](#syntax-end-tag "syntax-end-tag") to indicate where they end. The start and end tags of certain [normal elements](#normal-elements) can be [omitted](#syntax-tag-omission "syntax-tag-omission"), as described below in the section on [optional tags](#syntax-tag-omission "syntax-tag-omission"). Those that cannot be omitted must not be omitted. [Void elements](#void-elements) only have a start tag; end tags must not be specified for [void elements](#void-elements). [Foreign elements](#foreign-elements) must either have a start tag and an end tag, or a start tag that is marked as self-closing, in which case they must not have an end tag.

The [contents](content-models.html#concept-html-contents "concept-html-contents") of the element must be placed between just after the start tag (which [might be implied, in certain cases](#syntax-tag-omission "syntax-tag-omission")) and just before the end tag (which again, [might be implied in certain cases](#syntax-tag-omission "syntax-tag-omission")). The exact allowed contents of each individual element depend on the [content model](content-models.html#content-models "content models") of that element, as described earlier in this specification. Elements must not contain content that their content model disallows. In addition to the restrictions placed on the contents by those content models, however, the five types of elements have additional _syntactic_ requirements.

[Void elements](#void-elements) can't have any contents (since there's no end tag, no content can be put between the start tag and the end tag).

[Raw text elements](#raw-text-elements) can have [text](#syntax-text "syntax-text"), though it has [restrictions](#cdata-rcdata-restrictions) described below.

[Escapable raw text elements](#escapable-raw-text-elements) can have [text](#syntax-text "syntax-text") and [character references](#syntax-charref "syntax-charref"), but the text must not contain an [ambiguous ampersand](#syntax-ambiguous-ampersand "syntax-ambiguous-ampersand"). There are also [further restrictions](#cdata-rcdata-restrictions) described below.

[Foreign elements](#foreign-elements) whose start tag is marked as self-closing can't have any contents (since, again, as there's no end tag, no content can be put between the start tag and the end tag). [Foreign elements](#foreign-elements) whose start tag is _not_ marked as self-closing can have [text](#syntax-text "syntax-text"), [character references](#syntax-charref "syntax-charref"), [CDATA sections](#syntax-cdata "syntax-cdata"), other [elements](#syntax-elements "syntax-elements"), and [comments](#syntax-comments "syntax-comments"), but the text must not contain the character U+003C LESS-THAN SIGN (<) or an [ambiguous ampersand](#syntax-ambiguous-ampersand "syntax-ambiguous-ampersand").

<div class="note">
The HTML syntax does not support namespace declarations, even in [foreign elements](#foreign-elements).

For instance, consider the following HTML fragment:

<pre><p>
 <svg>
  <metadata>
   <!-- this is invalid -->
   <cdr:license xmlns:cdr="http://www.example.com/cdr/metadata" name="MIT"/>
  </metadata>
 </svg>
</p></pre>

The innermost element, `cdr:license`, is actually in the SVG namespace, as the "`xmlns:cdr`" attribute has no effect (unlike in XML). In fact, as the comment in the fragment above says, the fragment is actually non-conforming. This is because the SVG specification does not define any elements called "`cdr:license`" in the SVG namespace.

</div>

[Normal elements](#normal-elements) can have [text](#syntax-text "syntax-text"), [character references](#syntax-charref "syntax-charref"), other [elements](#syntax-elements "syntax-elements"), and [comments](#syntax-comments "syntax-comments"), but the text must not contain the character U+003C LESS-THAN SIGN (<) or an [ambiguous ampersand](#syntax-ambiguous-ampersand "syntax-ambiguous-ampersand"). Some [normal elements](#normal-elements) also have [yet more restrictions](#element-restrictions) on what content they are allowed to hold, beyond the restrictions imposed by the content model and those described in this paragraph. Those restrictions are described below.

Tags contain a <dfn title="syntax-tag-name" id="syntax-tag-name">tag name</dfn>, giving the element's name. HTML elements all have names that only use [alphanumeric ASCII characters](common-microsyntaxes.html#alphanumeric-ascii-characters). In the HTML syntax, tag names, even those for [foreign elements](#foreign-elements), may be written with any mix of lower- and uppercase letters that, when converted to all-lowercase, matches the element's tag name; tag names are case-insensitive.

##### <span class="secno">17.1.2.1 </span>Start tags

<dfn title="syntax-start-tag" id="syntax-start-tag">Start tags</dfn> must have the following format:

1.  The first character of a start tag must be a U+003C LESS-THAN SIGN character (<).
2.  The next few characters of a start tag must be the element's [tag name](#syntax-tag-name "syntax-tag-name").
3.  If there are to be any attributes in the next step, there must first be one or more [space characters](common-microsyntaxes.html#space-character "space character").
4.  Then, the start tag may have a number of attributes, the [syntax for which](#syntax-attributes "syntax-attributes") is described below. Attributes must be separated from each other by one or more [space characters](common-microsyntaxes.html#space-character "space character").
5.  After the attributes, or after the [tag name](#syntax-tag-name "syntax-tag-name") if there are no attributes, there may be one or more [space characters](common-microsyntaxes.html#space-character "space character"). (Some attributes are required to be followed by a space. See the [attributes section](#syntax-attributes "syntax-attributes") below.)
6.  Then, if the element is one of the [void elements](#void-elements), or if the element is a [foreign element](#foreign-elements "foreign elements"), then there may be a single U+002F SOLIDUS character (/). This character has no effect on [void elements](#void-elements), but on [foreign elements](#foreign-elements) it marks the start tag as self-closing.
7.  Finally, start tags must be closed by a U+003E GREATER-THAN SIGN character (>).

##### <span class="secno">17.1.2.2 </span>End tags

<dfn title="syntax-end-tag" id="syntax-end-tag">End tags</dfn> must have the following format:

1.  The first character of an end tag must be a U+003C LESS-THAN SIGN character (<).
2.  The second character of an end tag must be a U+002F SOLIDUS character (/).
3.  The next few characters of an end tag must be the element's [tag name](#syntax-tag-name "syntax-tag-name").
4.  After the tag name, there may be one or more [space characters](common-microsyntaxes.html#space-character "space character").
5.  Finally, end tags must be closed by a U+003E GREATER-THAN SIGN character (>).

##### <span class="secno">17.1.2.3 </span>Attributes

<dfn title="syntax-attributes" id="syntax-attributes">Attributes</dfn> for an element are expressed inside the element's start tag.

Attributes have a name and a value. <dfn title="syntax-attribute-name" id="syntax-attribute-name">Attribute names</dfn> must consist of one or more characters other than the [space characters](common-microsyntaxes.html#space-character "space character"), U+0000 NULL, U+0022 QUOTATION MARK ("), U+0027 APOSTROPHE ('), U+003E GREATER-THAN SIGN (>), U+002F SOLIDUS (/), and U+003D EQUALS SIGN (=) characters, the [control characters](common-microsyntaxes.html#control-characters), and any characters that are not defined by Unicode. In the HTML syntax, attribute names, even those for [foreign elements](#foreign-elements), may be written with any mix of lower- and uppercase letters that are an [ASCII case-insensitive](infrastructure.html#ascii-case-insensitive) match for the attribute's name.

<dfn title="syntax-attribute-value" id="syntax-attribute-value">Attribute values</dfn> are a mixture of [text](#syntax-text "syntax-text") and [character references](#syntax-charref "syntax-charref"), except with the additional restriction that the text cannot contain an [ambiguous ampersand](#syntax-ambiguous-ampersand "syntax-ambiguous-ampersand").

Attributes can be specified in four different ways:

<dl>
<dt>Empty attribute syntax</dt>

<dd>
Just the [attribute name](#syntax-attribute-name "syntax-attribute-name"). The value is implicitly the empty string.

<div class="example">
In the following example, the `[disabled](association-of-controls-and-forms.html#attr-fe-disabled)` attribute is given with the empty attribute syntax:

<pre><input _disabled_></pre>

</div>

If an attribute using the empty attribute syntax is to be followed by another attribute, then there must be a [space character](common-microsyntaxes.html#space-character) separating the two.

</dd>

<dt id="unquoted">Unquoted attribute value syntax</dt>

<dd>
The [attribute name](#syntax-attribute-name "syntax-attribute-name"), followed by zero or more [space characters](common-microsyntaxes.html#space-character "space character"), followed by a single U+003D EQUALS SIGN character, followed by zero or more [space characters](common-microsyntaxes.html#space-character "space character"), followed by the [attribute value](#syntax-attribute-value "syntax-attribute-value"), which, in addition to the requirements given above for attribute values, must not contain any literal [space characters](common-microsyntaxes.html#space-character "space character"), any U+0022 QUOTATION MARK characters ("), U+0027 APOSTROPHE characters ('), U+003D EQUALS SIGN characters (=), U+003C LESS-THAN SIGN characters (<), U+003E GREATER-THAN SIGN characters (>), or U+0060 GRAVE ACCENT characters (`), and must not be the empty string.

<div class="example">
In the following example, the `[value](the-input-element.html#attr-input-value)` attribute is given with the unquoted attribute value syntax:

<pre><input _value=yes_></pre>

</div>

If an attribute using the unquoted attribute syntax is to be followed by another attribute or by the optional U+002F SOLIDUS character (/) allowed in step 6 of the [start tag](#syntax-start-tag "syntax-start-tag") syntax above, then there must be a [space character](common-microsyntaxes.html#space-character) separating the two.

</dd>

<dt>Single-quoted attribute value syntax</dt>

<dd>
The [attribute name](#syntax-attribute-name "syntax-attribute-name"), followed by zero or more [space characters](common-microsyntaxes.html#space-character "space character"), followed by a single U+003D EQUALS SIGN character, followed by zero or more [space characters](common-microsyntaxes.html#space-character "space character"), followed by a single U+0027 APOSTROPHE character ('), followed by the [attribute value](#syntax-attribute-value "syntax-attribute-value"), which, in addition to the requirements given above for attribute values, must not contain any literal U+0027 APOSTROPHE characters ('), and finally followed by a second single U+0027 APOSTROPHE character (').

<div class="example">
In the following example, the `[type](the-input-element.html#attr-input-type)` attribute is given with the single-quoted attribute value syntax:

<pre><input _type='checkbox'_></pre>

</div>

If an attribute using the single-quoted attribute syntax is to be followed by another attribute, then there must be a [space character](common-microsyntaxes.html#space-character) separating the two.

</dd>

<dt>Double-quoted attribute value syntax</dt>

<dd>
The [attribute name](#syntax-attribute-name "syntax-attribute-name"), followed by zero or more [space characters](common-microsyntaxes.html#space-character "space character"), followed by a single U+003D EQUALS SIGN character, followed by zero or more [space characters](common-microsyntaxes.html#space-character "space character"), followed by a single U+0022 QUOTATION MARK character ("), followed by the [attribute value](#syntax-attribute-value "syntax-attribute-value"), which, in addition to the requirements given above for attribute values, must not contain any literal U+0022 QUOTATION MARK characters ("), and finally followed by a second single U+0022 QUOTATION MARK character (").

<div class="example">
In the following example, the `[name](association-of-controls-and-forms.html#attr-fe-name)` attribute is given with the double-quoted attribute value syntax:

<pre><input _name="be evil"_></pre>

</div>

If an attribute using the double-quoted attribute syntax is to be followed by another attribute, then there must be a [space character](common-microsyntaxes.html#space-character) separating the two.

</dd>

</dl>

There must never be two or more attributes on the same start tag whose names are an [ASCII case-insensitive](infrastructure.html#ascii-case-insensitive) match for each other.

* * *

When a [foreign element](#foreign-elements "foreign elements") has one of the namespaced attributes given by the local name and namespace of the first and second cells of a row from the following table, it must be written using the name given by the third cell from the same row.

<table>
<thead>
<tr>
<th>Local name</th>

<th>Namespace</th>

<th>Attribute name</th>

</tr>

</thead>

<tbody>
<tr>
<td>`actuate`</td>

<td>[XLink namespace](urls.html#xlink-namespace)</td>

<td>`xlink:actuate`</td>

</tr>

<tr>
<td>`arcrole`</td>

<td>[XLink namespace](urls.html#xlink-namespace)</td>

<td>`xlink:arcrole`</td>

</tr>

<tr>
<td>`href`</td>

<td>[XLink namespace](urls.html#xlink-namespace)</td>

<td>`xlink:href`</td>

</tr>

<tr>
<td>`role`</td>

<td>[XLink namespace](urls.html#xlink-namespace)</td>

<td>`xlink:role`</td>

</tr>

<tr>
<td>`show`</td>

<td>[XLink namespace](urls.html#xlink-namespace)</td>

<td>`xlink:show`</td>

</tr>

<tr>
<td>`title`</td>

<td>[XLink namespace](urls.html#xlink-namespace)</td>

<td>`xlink:title`</td>

</tr>

<tr>
<td>`type`</td>

<td>[XLink namespace](urls.html#xlink-namespace)</td>

<td>`xlink:type`</td>

</tr>

<tr>
<td>`base`</td>

<td>[XML namespace](urls.html#xml-namespace)</td>

<td>`xml:base`</td>

</tr>

<tr>
<td>`lang`</td>

<td>[XML namespace](urls.html#xml-namespace)</td>

<td>`xml:lang`</td>

</tr>

<tr>
<td>`space`</td>

<td>[XML namespace](urls.html#xml-namespace)</td>

<td>`xml:space`</td>

</tr>

<tr>
<td>`xmlns`</td>

<td>[XMLNS namespace](urls.html#xmlns-namespace)</td>

<td>`xmlns`</td>

</tr>

<tr>
<td>`xlink`</td>

<td>[XMLNS namespace](urls.html#xmlns-namespace)</td>

<td>`xmlns:xlink`</td>

</tr>

</tbody>

</table>

No other namespaced attribute can be expressed in [the HTML syntax](#syntax).

Whether the attributes in the table above are conforming or not is defined by other specifications (e.g. the SVG and MathML specifications); this section only describes the syntax rules if the attributes are serialised using the HTML syntax.

##### <span class="secno">17.1.2.4 </span>Optional tags

Certain tags can be <dfn title="syntax-tag-omission" id="syntax-tag-omission">omitted</dfn>.

Omitting an element's [start tag](#syntax-start-tag "syntax-start-tag") in the situations described below does not mean the element is not present; it is implied, but it is still there. For example, an HTML document always has a root `[html](semantics.html#the-html-element)` element, even if the string `<html>` doesn't appear anywhere in the markup.

An `[html](semantics.html#the-html-element)` element's [start tag](#syntax-start-tag "syntax-start-tag") may be omitted if the first thing inside the `[html](semantics.html#the-html-element)` element is not a [comment](#syntax-comments "syntax-comments").

<div class="example">
For example, in the following case it's ok to remove the "`<html>`" tag:

<pre><!DOCTYPE HTML>
**<html>**
  <head>
    <title>Hello</title>
  </head>
  <body>
    <p>Welcome to this example.</p>
  </body>
</html></pre>

Doing so would make the document look like this:

<pre><!DOCTYPE HTML>

  <head>
    <title>Hello</title>
  </head>
  <body>
    <p>Welcome to this example.</p>
  </body>
</html></pre>

This has the exact same DOM. In particular, note that white space around the root element is ignored by the parser. The following example would also have the exact same DOM:

<pre><!DOCTYPE HTML><head>
    <title>Hello</title>
  </head>
  <body>
    <p>Welcome to this example.</p>
  </body>
</html></pre>

However, in the following example, removing the start tag moves the comment to before the `[html](semantics.html#the-html-element)` element:

<pre><!DOCTYPE HTML>
<html>
  **<!-- where is this comment in the DOM? -->**
  <head>
    <title>Hello</title>
  </head>
  <body>
    <p>Welcome to this example.</p>
  </body>
</html></pre>

With the tag removed, the document actually turns into the same as this:

<pre><!DOCTYPE HTML>
<!-- where is this comment in the DOM? -->
<small><html></small>
  <head>
    <title>Hello</title>
  </head>
  <body>
    <p>Welcome to this example.</p>
  </body>
</html></pre>

This is why the tag can only be removed if it is not followed by a comment: removing the tag when there is a comment there changes the document's resulting parse tree. Of course, if the position of the comment does not matter, then the tag can be omitted, as if the comment had been moved to before the start tag in the first place.

</div>

An `[html](semantics.html#the-html-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[html](semantics.html#the-html-element)` element is not immediately followed by a [comment](#syntax-comments "syntax-comments").

A `[head](semantics.html#the-head-element)` element's [start tag](#syntax-start-tag "syntax-start-tag") may be omitted if the element is empty, or if the first thing inside the `[head](semantics.html#the-head-element)` element is an element.

A `[head](semantics.html#the-head-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[head](semantics.html#the-head-element)` element is not immediately followed by a [space character](common-microsyntaxes.html#space-character) or a [comment](#syntax-comments "syntax-comments").

A `[body](sections.html#the-body-element)` element's [start tag](#syntax-start-tag "syntax-start-tag") may be omitted if the element is empty, or if the first thing inside the `[body](sections.html#the-body-element)` element is not a [space character](common-microsyntaxes.html#space-character) or a [comment](#syntax-comments "syntax-comments"), except if the first thing inside the `[body](sections.html#the-body-element)` element is a `[meta](semantics.html#the-meta-element)`, `[link](semantics.html#the-link-element)`, `[script](scripting-1.html#the-script-element)`, `[style](semantics.html#the-style-element)`, or `[template](scripting-1.html#the-template-element)` element.

A `[body](sections.html#the-body-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[body](sections.html#the-body-element)` element is not immediately followed by a [comment](#syntax-comments "syntax-comments").

<div class="example">
Note that in the example above, the `[head](semantics.html#the-head-element)` element start and end tags, and the `[body](sections.html#the-body-element)` element start tag, can't be omitted, because they are surrounded by white space:

<pre><!DOCTYPE HTML>
<html><head><title>Hello</title></head><body><p>Welcome to this example.</p>
  </body>
</html></pre>

(The `[body](sections.html#the-body-element)` and `[html](semantics.html#the-html-element)` element end tags could be omitted without trouble; any spaces after those get parsed into the `[body](sections.html#the-body-element)` element anyway.)

Usually, however, white space isn't an issue. If we first remove the white space we don't care about:

<pre><!DOCTYPE HTML><html><head><title>Hello</title></head><body><p>Welcome to this example.</p></body></html></pre>

Then we can omit a number of tags without affecting the DOM:

<pre><!DOCTYPE HTML><title>Hello</title><p>Welcome to this example.</p></pre>

At that point, we can also add some white space back:

<pre><!DOCTYPE HTML>
<title>Hello</title>
<p>Welcome to this example.</p></pre>

This would be equivalent to this document, with the omitted tags shown in their parser-implied positions; the only white space text node that results from this is the newline at the end of the `[head](semantics.html#the-head-element)` element:

<pre><!DOCTYPE HTML>
<small><html><head></small><title>Hello</title>
<small></head><body></small><p>Welcome to this example.</p><small></body></html></small></pre>

</div>

An `[li](grouping-content.html#the-li-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[li](grouping-content.html#the-li-element)` element is immediately followed by another `[li](grouping-content.html#the-li-element)` element or if there is no more content in the parent element.

A `[dt](grouping-content.html#the-dt-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[dt](grouping-content.html#the-dt-element)` element is immediately followed by another `[dt](grouping-content.html#the-dt-element)` element or a `[dd](grouping-content.html#the-dd-element)` element.

A `[dd](grouping-content.html#the-dd-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[dd](grouping-content.html#the-dd-element)` element is immediately followed by another `[dd](grouping-content.html#the-dd-element)` element or a `[dt](grouping-content.html#the-dt-element)` element, or if there is no more content in the parent element.

A `[p](grouping-content.html#the-p-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[p](grouping-content.html#the-p-element)` element is immediately followed by an `[address](sections.html#the-address-element)`, `[article](sections.html#the-article-element)`, `[aside](sections.html#the-aside-element)`, `[blockquote](grouping-content.html#the-blockquote-element)`, `[div](grouping-content.html#the-div-element)`, `[dl](grouping-content.html#the-dl-element)`, `[fieldset](the-button-element.html#the-fieldset-element)`, `[footer](sections.html#the-footer-element)`, `[form](forms.html#the-form-element)`, `[h1](sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements)`, `[h2](sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements)`, `[h3](sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements)`, `[h4](sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements)`, `[h5](sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements)`, `[h6](sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements)`, `[header](sections.html#the-header-element)`, `[hgroup](sections.html#the-hgroup-element)`, `[hr](grouping-content.html#the-hr-element)`, `[main](grouping-content.html#the-main-element)`, `[menu](interactive-elements.html#the-menu-element)`, `[nav](sections.html#the-nav-element)`, `[ol](grouping-content.html#the-ol-element)`, `[p](grouping-content.html#the-p-element)`, `[pre](grouping-content.html#the-pre-element)`, `[section](sections.html#the-section-element)`, `[table](tabular-data.html#the-table-element)`, or `[ul](grouping-content.html#the-ul-element)`, element, or if there is no more content in the parent element and the parent element is not an `[a](text-level-semantics.html#the-a-element)` element.

<div class="example">
We can thus simplify the earlier example further:

<pre><!DOCTYPE HTML><title>Hello</title><p>Welcome to this example.<small></p></small></pre>

</div>

An `[rt](text-level-semantics.html#the-rt-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[rt](text-level-semantics.html#the-rt-element)` element is immediately followed by an `[rt](text-level-semantics.html#the-rt-element)` or `[rp](text-level-semantics.html#the-rp-element)` element, or if there is no more content in the parent element.

An `[rp](text-level-semantics.html#the-rp-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[rp](text-level-semantics.html#the-rp-element)` element is immediately followed by an `[rt](text-level-semantics.html#the-rt-element)` or `[rp](text-level-semantics.html#the-rp-element)` element, or if there is no more content in the parent element.

An `[optgroup](the-button-element.html#the-optgroup-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[optgroup](the-button-element.html#the-optgroup-element)` element is immediately followed by another `[optgroup](the-button-element.html#the-optgroup-element)` element, or if there is no more content in the parent element.

An `[option](the-button-element.html#the-option-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[option](the-button-element.html#the-option-element)` element is immediately followed by another `[option](the-button-element.html#the-option-element)` element, or if it is immediately followed by an `[optgroup](the-button-element.html#the-optgroup-element)` element, or if there is no more content in the parent element.

A `[colgroup](tabular-data.html#the-colgroup-element)` element's [start tag](#syntax-start-tag "syntax-start-tag") may be omitted if the first thing inside the `[colgroup](tabular-data.html#the-colgroup-element)` element is a `[col](tabular-data.html#the-col-element)` element, and if the element is not immediately preceded by another `[colgroup](tabular-data.html#the-colgroup-element)` element whose [end tag](#syntax-end-tag "syntax-end-tag") has been omitted. (It can't be omitted if the element is empty.)

A `[colgroup](tabular-data.html#the-colgroup-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[colgroup](tabular-data.html#the-colgroup-element)` element is not immediately followed by a [space character](common-microsyntaxes.html#space-character) or a [comment](#syntax-comments "syntax-comments").

A `[caption](tabular-data.html#the-caption-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[caption](tabular-data.html#the-caption-element)` element is not immediately followed by a [space character](common-microsyntaxes.html#space-character) or a [comment](#syntax-comments "syntax-comments").

A `[thead](tabular-data.html#the-thead-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[thead](tabular-data.html#the-thead-element)` element is immediately followed by a `[tbody](tabular-data.html#the-tbody-element)` or `[tfoot](tabular-data.html#the-tfoot-element)` element.

A `[tbody](tabular-data.html#the-tbody-element)` element's [start tag](#syntax-start-tag "syntax-start-tag") may be omitted if the first thing inside the `[tbody](tabular-data.html#the-tbody-element)` element is a `[tr](tabular-data.html#the-tr-element)` element, and if the element is not immediately preceded by a `[tbody](tabular-data.html#the-tbody-element)`, `[thead](tabular-data.html#the-thead-element)`, or `[tfoot](tabular-data.html#the-tfoot-element)` element whose [end tag](#syntax-end-tag "syntax-end-tag") has been omitted. (It can't be omitted if the element is empty.)

A `[tbody](tabular-data.html#the-tbody-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[tbody](tabular-data.html#the-tbody-element)` element is immediately followed by a `[tbody](tabular-data.html#the-tbody-element)` or `[tfoot](tabular-data.html#the-tfoot-element)` element, or if there is no more content in the parent element.

A `[tfoot](tabular-data.html#the-tfoot-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[tfoot](tabular-data.html#the-tfoot-element)` element is immediately followed by a `[tbody](tabular-data.html#the-tbody-element)` element, or if there is no more content in the parent element.

A `[tr](tabular-data.html#the-tr-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[tr](tabular-data.html#the-tr-element)` element is immediately followed by another `[tr](tabular-data.html#the-tr-element)` element, or if there is no more content in the parent element.

A `[td](tabular-data.html#the-td-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[td](tabular-data.html#the-td-element)` element is immediately followed by a `[td](tabular-data.html#the-td-element)` or `[th](tabular-data.html#the-th-element)` element, or if there is no more content in the parent element.

A `[th](tabular-data.html#the-th-element)` element's [end tag](#syntax-end-tag "syntax-end-tag") may be omitted if the `[th](tabular-data.html#the-th-element)` element is immediately followed by a `[td](tabular-data.html#the-td-element)` or `[th](tabular-data.html#the-th-element)` element, or if there is no more content in the parent element.

<div class="example">
The ability to omit all these table-related tags makes table markup much terser.

Take this example:

<pre><table>
 <caption>37547 TEE Electric Powered Rail Car Train Functions (Abbreviated)</caption>
 <colgroup><col><col><col></colgroup>
 <thead>
  <tr>
   <th>Function</th>
   <th>Control Unit</th>
   <th>Central Station</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>Headlights</td>
   <td>✔</td>
   <td>✔</td>
  </tr>
  <tr>
   <td>Interior Lights</td>
   <td>✔</td>
   <td>✔</td>
  </tr>
  <tr>
   <td>Electric locomotive operating sounds</td>
   <td>✔</td>
   <td>✔</td>
  </tr>
  <tr>
   <td>Engineer's cab lighting</td>
   <td></td>
   <td>✔</td>
  </tr>
  <tr>
   <td>Station Announcements - Swiss</td>
   <td></td>
   <td>✔</td>
  </tr>
 </tbody>
</table></pre>

The exact same table, modulo some white space differences, could be marked up as follows:

<pre><table>
 <caption>37547 TEE Electric Powered Rail Car Train Functions (Abbreviated)
 <colgroup><col><col><col>
 <thead>
  <tr>
   <th>Function
   <th>Control Unit
   <th>Central Station
 <tbody>
  <tr>
   <td>Headlights
   <td>✔
   <td>✔
  <tr>
   <td>Interior Lights
   <td>✔
   <td>✔
  <tr>
   <td>Electric locomotive operating sounds
   <td>✔
   <td>✔
  <tr>
   <td>Engineer's cab lighting
   <td>
   <td>✔
  <tr>
   <td>Station Announcements - Swiss
   <td>
   <td>✔
</table></pre>

Since the cells take up much less room this way, this can be made even terser by having each row on one line:

<pre><table>
 <caption>37547 TEE Electric Powered Rail Car Train Functions (Abbreviated)
 <colgroup><col><col><col>
 <thead>
  <tr> <th>Function                              <th>Control Unit     <th>Central Station
 <tbody>
  <tr> <td>Headlights                            <td>✔                <td>✔
  <tr> <td>Interior Lights                       <td>✔                <td>✔
  <tr> <td>Electric locomotive operating sounds  <td>✔                <td>✔
  <tr> <td>Engineer's cab lighting               <td>                 <td>✔
  <tr> <td>Station Announcements - Swiss         <td>                 <td>✔
</table></pre>

The only differences between these tables, at the DOM level, is with the precise position of the (in any case semantically-neutral) white space.

</div>

**However**, a [start tag](#syntax-start-tag "syntax-start-tag") must never be omitted if it has any attributes.

<div class="example">
Returning to the earlier example with all the white space removed and then all the optional tags removed:

<pre><!DOCTYPE HTML><title>Hello</title><p>Welcome to this example.</pre>

If the `[body](sections.html#the-body-element)` element in this example had to have a `[class](content-models.html#classes)` attribute and the `[html](semantics.html#the-html-element)` element had to have a `[lang](content-models.html#attr-lang)` attribute, the markup would have to become:

<pre><!DOCTYPE HTML><html lang="en"><title>Hello</title><body class="demo"><p>Welcome to this example.</pre>

</div>

This section assumes that the document is conforming, in particular, that there are no [content model](content-models.html#content-models "content models") violations. Omitting tags in the fashion described in this section in a document that does not conform to the [content models](content-models.html#content-models) described in this specification is likely to result in unexpected DOM differences (this is, in part, what the content models are designed to avoid).

##### <span class="secno">17.1.2.5 </span>Restrictions on content models

For historical reasons, certain elements have extra restrictions beyond even the restrictions given by their content model.

A `[table](tabular-data.html#the-table-element)` element must not contain `[tr](tabular-data.html#the-tr-element)` elements, even though these elements are technically allowed inside `[table](tabular-data.html#the-table-element)` elements according to the content models described in this specification. (If a `[tr](tabular-data.html#the-tr-element)` element is put inside a `[table](tabular-data.html#the-table-element)` in the markup, it will in fact imply a `[tbody](tabular-data.html#the-tbody-element)` start tag before it.)

A single [newline](#syntax-newlines "syntax-newlines") may be placed immediately after the [start tag](#syntax-start-tag "syntax-start-tag") of `[pre](grouping-content.html#the-pre-element)` and `[textarea](the-button-element.html#the-textarea-element)` elements. This does not affect the processing of the element. The otherwise optional [newline](#syntax-newlines "syntax-newlines") _must_ be included if the element's contents themselves start with a [newline](#syntax-newlines "syntax-newlines") (because otherwise the leading newline in the contents would be treated like the optional newline, and ignored).

<div class="example">
The following two `[pre](grouping-content.html#the-pre-element)` blocks are equivalent:

<pre><pre>Hello</pre></pre>

<pre><pre>  
Hello</pre></pre>

</div>

##### <span class="secno">17.1.2.6 </span>Restrictions on the contents of raw text and escapable raw text elements

The text in [raw text](#raw-text-elements "raw text elements") and [escapable raw text elements](#escapable-raw-text-elements) must not contain any occurrences of the string "`</`" (U+003C LESS-THAN SIGN, U+002F SOLIDUS) followed by characters that case-insensitively match the tag name of the element followed by one of U+0009 CHARACTER TABULATION (tab), U+000A LINE FEED (LF), U+000C FORM FEED (FF), U+000D CARRIAGE RETURN (CR), U+0020 SPACE, U+003E GREATER-THAN SIGN (>), or U+002F SOLIDUS (/).

#### <span class="secno">17.1.3 </span>Text

<dfn title="syntax-text" id="syntax-text">Text</dfn> is allowed inside elements, attribute values, and comments. Extra constraints are placed on what is and what is not allowed in text based on where the text is to be put, as described in the other sections.

##### <span class="secno">17.1.3.1 </span>Newlines

<dfn title="syntax-newlines" id="syntax-newlines">Newlines</dfn> in HTML may be represented either as U+000D CARRIAGE RETURN (CR) characters, U+000A LINE FEED (LF) characters, or pairs of U+000D CARRIAGE RETURN (CR), U+000A LINE FEED (LF) characters in that order.

Where [character references](#syntax-charref "syntax-charref") are allowed, a character reference of a U+000A LINE FEED (LF) character (but not a U+000D CARRIAGE RETURN (CR) character) also represents a [newline](#syntax-newlines "syntax-newlines").

#### <span class="secno">17.1.4 </span>Character references

In certain cases described in other sections, [text](#syntax-text "syntax-text") may be mixed with <dfn title="syntax-charref" id="syntax-charref">character references</dfn>. These can be used to escape characters that couldn't otherwise legally be included in [text](#syntax-text "syntax-text").

Character references must start with a U+0026 AMPERSAND character (&). Following this, there are three possible kinds of character references:

<dl>
<dt>Named character references</dt>

<dd>The ampersand must be followed by one of the names given in the [named character references](named-character-references.html#named-character-references) section, using the same case.</dd>

<dt>Decimal numeric character reference</dt>

<dd>The ampersand must be followed by a U+0023 NUMBER SIGN character (#), followed by one or more [ASCII digits](common-microsyntaxes.html#ascii-digits), representing a base-ten integer that corresponds to a Unicode code point that is allowed according to the definition below. The digits must then be followed by a U+003B SEMICOLON character (;).</dd>

<dt>Hexadecimal numeric character reference</dt>

<dd>The ampersand must be followed by a U+0023 NUMBER SIGN character (#), which must be followed by either a U+0078 LATIN SMALL LETTER X character (x) or a U+0058 LATIN CAPITAL LETTER X character (X), which must then be followed by one or more [ASCII hex digits](common-microsyntaxes.html#ascii-hex-digits), representing a hexadecimal integer that corresponds to a Unicode code point that is allowed according to the definition below. The digits must then be followed by a U+003B SEMICOLON character (;).</dd>

</dl>

The numeric character reference forms described above are allowed to reference any Unicode code point other than U+0000, U+000D, permanently undefined Unicode characters (noncharacters), surrogates (U+D800–U+DFFF), and [control characters](common-microsyntaxes.html#control-characters) other than [space characters](common-microsyntaxes.html#space-character "space character").

An <dfn title="syntax-ambiguous-ampersand" id="syntax-ambiguous-ampersand">ambiguous ampersand</dfn> is a U+0026 AMPERSAND character (&) that is followed by one or more [alphanumeric ASCII characters](common-microsyntaxes.html#alphanumeric-ascii-characters), followed by a U+003B SEMICOLON character (;), where these characters do not match any of the names given in the [named character references](named-character-references.html#named-character-references) section.

#### <span class="secno">17.1.5 </span>CDATA sections

<dfn title="syntax-cdata" id="syntax-cdata">CDATA sections</dfn> must consist of the following components, in this order:

1.  The string "`<![CDATA[`".
2.  Optionally, [text](#syntax-text "syntax-text"), with the additional restriction that the text must not contain the string "`]]>`".
3.  The string "`]]>`".

<div class="example">
CDATA sections can only be used in foreign content (MathML or SVG). In this example, a CDATA section is used to escape the contents of an `ms` element:

<pre><p>You can add a string to a number, but this stringifies the number:</p>
<math>
 <ms><![CDATA[x<y]]></ms>
 <mo>+</mo>
 <mn>3</mn>
 <mo>=</mo>
 <ms><![CDATA[x<y3]]></ms>
</math></pre>

</div>

#### <span class="secno">17.1.6 </span>Comments

<dfn title="syntax-comments" id="syntax-comments">Comments</dfn> must start with the four character sequence U+003C LESS-THAN SIGN, U+0021 EXCLAMATION MARK, U+002D HYPHEN-MINUS, U+002D HYPHEN-MINUS (`<!--`). Following this sequence, the comment may have [text](#syntax-text "syntax-text"), with the additional restriction that the text must not start with a single U+003E GREATER-THAN SIGN character (>), nor start with a U+002D HYPHEN-MINUS character (-) followed by a U+003E GREATER-THAN SIGN (>) character, nor contain two consecutive U+002D HYPHEN-MINUS characters (`--`), nor end with a U+002D HYPHEN-MINUS character (-). Finally, the comment must be ended by the three character sequence U+002D HYPHEN-MINUS, U+002D HYPHEN-MINUS, U+003E GREATER-THAN SIGN (`-->`).

</section>

<div id="up-next"> [Up next

# 17.2 Named character references](named-character-references.html) </div>

<footer>
This document is a work in progress, if you spot something that you feel isn't quite right, please [raise an issue](https://github.com/benschwarz/developers.whatwg.org/issues), otherwise you'll find the source [on github.](https://github.com/benschwarz/developers.whatwg.org)

This version is maintained by [Ian Hickson](http://ln.hixie.ch/) and [Ben Schwarz](http://germanforblack.com).

</footer>

</div>

<script>var _gaq=[['_setAccount','UA-20869538-1'],['_trackPageview']];(function(d,t){ var g=d.createElement(t),s=d.getElementsByTagName(t)[0]; g.async=1;g.src='//www.google-analytics.com/ga.js';s.parentNode.insertBefore(g,s)}(document,'script'))</script>
<div id="sync">
Syncing for offline use…

</div>