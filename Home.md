## Introduction

This is a pure Java implementation of the JSON Schema draft (version 3 at the moment). It uses Jackson (http://jackson.codehaus.org) as its JSON manipulation library.

It can validate pretty much every schema. All section 5 of the draft is supported, except for "id" and "$schema" (which means hyperschema links are not supported either). Also, $ref is limited to URLs or JSON paths -- or a combination of both.

