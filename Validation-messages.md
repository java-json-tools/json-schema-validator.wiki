# Introduction

## Purpose

This page describes the current status of the validation message "API" as it currently stands in the implementation.

This page exists for two reasons:

* the API is there, but there is no Javadoc for it;
* I ask for ideas.

## Overview

There are three classes implied:

* <tt>ValidationReport</tt>: as its name says;
* <tt>ValidationMessage</tt>, an individual message of a validation report;
* <tt>ValidationDomain</tt>: what validation domain does this message apply to (see below).

For the recall, a <tt>ValidationReport</tt> is what you get out of a single instance validation using a <tt>JsonSchema</tt> instance. Prior to this development, all messages you put into a validation report were plain strings (and not very informative as that). But now, all this has changed.

<b>NOTE</b> to existing users: the <tt>.getMessages()</tt> method still exists, and still returns a list of strings; but they are _much_ more verbose than before.

<b>NOTE</b> to existing keyword implementors: read below, you <b>cannot</b> just stuff a plain string into a report anymore.

# Anatomy of a validation message

As mentioned above, the class used for this is <tt>ValidationMessage</tt>. You cannot instantiate one directly but have to use its builtin builder class (yeah, I am probably overusing this pattern).

## Mandatory fields

A message has three fields which <b>must</b> be set:

* <b>The validation domain</b>. Four validation domains are defined: ref resolving, syntax validation, instance validation and unknown. It is of course discouraged to use the latter -- and the first of them is only really useful for <tt>$ref</tt>, but it is a critical part which deserved its own domain.
* <b>The associated keyword</b>. This is a justification for the above, basically: for instance, you have a schema with a <tt>dependencies</tt> keyword; if there is a syntax error for that keyword in your schema, the domain will be syntax validation; if an instance fails to validate against an existing <tt>dependencies</tt> keyword entry, the domain will be instance validation.
* <b>The associated message</b>. Of course, you want to explicitly tell why this message was there in the first place, right?

So, there. The validation domain is set by the builder constructor, you don't have a choice (the argument is a <tt>ValidationDomain</tt> enum value). You set the associated keyword using <tt>.setKeyword()</tt> and the message using <tt>.setMessage()</tt>. <b>Any missing required field will yield a <tt>NullPointerException</tt> when you try to <tt>.build()</tt> the message!</b>

## Adding further information

Now, you can of course add further information to the message, and are in fact strongly advised to do so. For this, the method to use (on the builder, always) is <tt>.addInfo()</tt>. Its first argument is always a String. The second argument can be, in order of preference:

* a <tt>JsonNode</tt>,
* an <tt>int</tt>,
* any other object, or a collection of any object.

In the latter case, the appended information will be that object's <tt>.toString()</tt> result, or a JSON Array consisting of each of the underlying object's <tt>.toString()</tt> result. You can see where this is going: if you want to add your own object(s) into a validation report, it had better implement <tt>.toString()</tt> ;)

# User API

## Legacy: getting hold of all messages as plain strings

<tt>ValidationReport</tt>'s <tt>.getMessages()</tt> method is still there and still returns a <tt>List&lt;String&gt;</tt>. The difference there is that individual messages have now much more information (each message is the result of <tt>ValidationMessage</tt>'s <tt>.toString()</tt>).

## New: getting hold of all messages as JSON

There is a new method which you may prefer: <tt>.asJsonNode()</tt>. This will return a single JSON Object, where keys are JSON Pointers into the instance, and values are arrays of messages. Here is an example of an individual message reporting an instance validation failure for <tt>minimum</tt>:

```json
    {
        "domain": "validation",
        "keyword": "minimum",
        "message": "number is lower than the required minimum",
        "minimum": 0,
        "found": -1
    }
```

# API

## Reporting errors in sytax checkers

The prototype of the <tt>.checkSyntax()</tt> method has changed:

* before: <tt>void checkSyntax(final List&lt;String&gt; messages, final JsonNode schema);</tt>;
* now: <tt>void checkSyntax(final ValidationMessage.Builder msg, final List&lt;ValidationMessage&gt; messages, final JsonNode schema);</tt>

The provided <tt>ValidationMessage.Builder</tt> will have its validation domain (syntax) and keyword already filled for you. All you need to do is set the message, and add further information if need be.

In fact, more often than not you'll inherit from <tt>SimpleSyntaxChecker</tt> and will have to implement <tt>checkValue()</tt> instead which has exactly the same prototype (by the time you reach this method, you are guaranteed that the type of the keyword value is correct -- see the javadoc for more details). Here is the current implementation of <tt>checkValue()</tt> for the <tt>divisibleBy</tt> syntax checker:

```java
    @Override
    void checkValue(final ValidationMessage.Builder msg,
        final List<ValidationMessage> messages, final JsonNode schema)
    {
        final JsonNode node = schema.get(keyword);

        if (node.decimalValue().compareTo(ZERO) > 0)
            return;

        msg.setMessage("divisibleBy is not strictly greater than 0")
            .addInfo("value", node);

        messages.add(msg.build());
    }
```

## Reporting errors in keyword validators

The prototype of the validating method has not changed. However, as mentioned above, you cannot add plain strings to a <tt>ValidationReport</tt> anymore.

There is a utility method called <tt>newMsg()</tt> which will return a pre-filled <tt>ValidationMessage.Builder</tt> for you, with the domain (instance validation) and keyword. If you need to report errors, you will then call this <tt>newMsg()</tt> method and fill your information before adding the message to the report.

Here is the implementation of the <tt>.validate()</tt> method for the <tt>properties</tt> keyword:

```java
    @Override
    public void validate(final ValidationContext context,
        final ValidationReport report, final JsonNode instance)
    {
        final Set<String> fields = JacksonUtils.fieldNames(instance);

        if (fields.containsAll(required))
            return;

        final Set<String> missing = Sets.newTreeSet(required);
        missing.removeAll(fields);

        final ValidationMessage.Builder msg = newMsg()
            .addInfo("required", required).addInfo("missing", missing)
            .setMessage("required property(ies) not found");
        report.addMessage(msg.build());
    }
```

# Current JSON Schema for one validation message

Well, this is JSON Schema after all, right? You should be able to validate that message. So, just in case:

```json
    {
        "type": "object",
        "properties": {
            "domain": {
                "enum": [ "$ref resolving", "syntax", "validation", "unknown" ],
                "required": true
            },
            "keyword": {
                "type": "string",
                "required": true
            },
            "message": {
                "type": "string",
                "required": true
            }
        }
    }
```

A word of caution: yes, apart from the three defined properties, you can add as many keys to the object as you want, with as complex a (valid) JSON value you want. But think of your users, they probably will not thank you if you put a 3+ level deep object as a value ;)

