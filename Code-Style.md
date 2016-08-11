# Dart

## Formatting

### Margin

* Use a right margin of 100 characters and wrap lines that exceed it.

### Indentation

* Indent lines with a 4-space-width tab character or 4 spaces.
* Indent continued statements the same way.

```dart
void function() {
    print(function);
    
    dbManager.getConnection().innerConn.query(
        'SELECT * FROM users WHERE id = @userId', User, {'userId': userId});
}
```

### Spacing

* Use a space between keywords and other characters, but not in function calls. Shown below with `Entity ... {` and `if (` but `print(`.
* Leave a blank line between block statements and class members. Shown below with `if` and `switch`, constructor and `find()`.
* Place chained blocks with overlapping lines. Shown below with `if`/`else`.

```dart
class Entity extends Object with MetabolicsChange {
    Entity() {
        if (condition) {
            print(this);
        } else {
            print(super);
        }
        
        switch (variable) {
            case 1:
                print('something');
                break;
            case 2:
                print('something else');
                break;
        }
    }
    
    static void find() => ...
}
```

* Do not place spaces inside parentheses.
* Use a single space after commas.

```dart
// Bad
method( param1 , param2 );

// Good
method(param1, param2);
```

* Use a single space after named parameter delimiters.
* Place spaces on both sides of all binary operators.

```dart
// Good
trySetMetabolics('tester', img: 10, energy: 10, mood: 10);
num _subFromInteger([int other = 0]) => ...
x = y + 1;
z = w ?? 0;
y++;

// Bad
trySetMetabolics('tester', img:10, energy : 10, mood :10);
num _subFromInteger([int other=0]) => ...
x = y+1;
z=w ??0;
y ++;
```

## Identifiers

* Classes: `UpperCamelCase`
* Constants: `UPPER_SNAKE_CASE`
* Nearly Everything else: `lowerCamelCase`

```dart
class StreetEntity {
    static final int MAX_POPULATION = 20;
    
    static List<StreetEntity> getEntities(String tsid) => ...
}
```

## Imports

* Use a single import block for core, CoU, and pub packages.
* Sort in alphabetical order.

```dart
import 'dart:async';
import 'dart:math';

import 'package:intl/intl.dart';
import 'package:redstone/redstone.dart';

import 'package:coUserver/common/util.dart';
import 'package:coUserver/entities/entity.dart';
```

## String Syntax

* Use single quotes. If you must escape single quotes, use double quotes. If you then must escape the single quotes, use single quotes and escape the double quotes.
* When wrapping strings over multiple lines, use adjacent string concatenation instead of the `+` operator. Place spaces at the beginning of the lines, if needed.
* Use string interpolation instead of concatenation where possible. Omit braces unless necessary.

```dart
// Nothing needs escaping
import 'package:coUserver/common/util.dart';

// Avoid escaping the apostrophe
String response = "I don't see why not.";

// Avoid escaping the attribute delimeters.
String html = '<div class="container">I don\'t see why not.</div>';

// Wrapped string, avoiding escaping a PSQL string
String query = "SELECT *"
    " FROM users"
    " WHERE id = @userId AND username = 'tester'";
    
// Concatenation through interpolation
String message = 'Hi, $username!';

// Must use interpolation delimeters here
String message2 = 'Hi, ${user.username}!';
```

## Types

* Always use static typing.
* Yes, even in parameterized types.

```dart
// Bad

main() {
    var something;
    Map data;
}

Future getBuffs() => _getBuffs();
// Only use Future without parameters for
// Future<void> or Future<dynamic>

// Good

void main() {
    int something;
    Map<String, int> data;   
}

Future<List<Buff>> getBuffs() async => await _getBuffs();
```

* If you must mix types, use dynamic.

```dart
// Bad
Object getEntity(Object id) {
    if (id is int) {
        return _findEntity(id);
    } else { // Also don't assume it's a string otherwise
        return _findEntity(int.parse(id));
    }
}

// Good
StreetEntity getEntity(dynamic id) {
    if (id is int) {
        return _findEntity(id);
    } else if (id is String) {
        return _findEntity(int.parse(id));
    }
}
```

## Object Literals

Use shorthand literals instead of constructors, if available.

```dart
// Bad
return new List();
return new Map();

// Good
return [];
return {};
```

# HTML

## Formatting

### Indentation

* Indent lines with a 2-space-width tab character or 2 spaces.

```html
<html>
  <body></body>
</html>
```

## Semantics

* Use HTML5 (and declare the doctype)
* Always set the title
* Comment and separate main page sections
* Use semantic elements

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Test Page</title>
  </head>
  <body>
    <!-- Header -->
    <nav id="top" class="navbar"></nav>
    
    <!-- Main -->
    <main id="container"></main>
    
    <!-- Footer -->
    <footer id="bottom" class="footer"></footer>
  </body>
</html>
```