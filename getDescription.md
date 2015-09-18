Добрый человек Mike Hale, пусть земля ему будет пухом, в какой-то момент написал пост о том, как искать AM-значения.

> Не все значения можно получить через АМ и не все можно задать, но такие случаи скорее исключение

```javascript
var desc = getDescriptor(charIDToTypeID('Lyr '));

function getDescriptor(psClass, psKey) {
    var ref;
    ref = new ActionReference();
    if (psKey != undefined) ref.putProperty(charIDToTypeID("Prpr"), psKey);
    ref.putEnumerated(psClass, charIDToTypeID("Ordn"), charIDToTypeID("Trgt"));
    return psKey != undefined ? executeActionGet(ref).getObjectValue(psKey) : executeActionGet(ref);
}

if (desc.typename == 'ActionReference') {
    var c = desc.count;
    for (var i = 0; i < c; i++) { //enumerate reference. use getForm() to determine which get method to use
        $.writeln('Key ' + zeroPad(i + 1, 2) + ' = ' + desc.getReference(i).getIndex());
    }
}

if (desc.typename == 'ActionList') {
    var c = desc.count;
    for (var i = 0; i < c; i++) { //enumerate list
        $.writeln('Key ' + zeroPad(i + 1, 2) + ' = ' + desc.getType(i))
    }
}

if (desc.typename == 'ActionDescriptor') {
    var c = desc.count;
    for (var i = 0; i < c; i++) { //enumerate descriptor's keys
        $.writeln('Key ' + zeroPad(i + 1, 2) + ' = ' + IDTz(desc.getKey(i)) + ' : ' + desc.getType(desc.getKey(i)))
    }
}

function IDTz(id) {
    var isCharID = false;
    try {
        if (new String(id).length == 10) {
            isCharID = true;
            var charID = '"' + typeIDToCharID(id) + '"';
            var stringID = '"' + typeIDToStringID(id) + '"';
            if (stringID.length <= 2) {
                stringID = '  NA   ';
            } else {
                while (stringID.length < 25) {
                    stringID += ' ';
                }
            }
        } else {
            var charID = ' NA  ';
            var stringID = '"' + typeIDToStringID(id) + '"';
            while (stringID.length < 25) {
                stringID += ' ';
            }
        }
    } catch (e) {}
    return charID + ' | ' + stringID;
}

function zeroPad(num, pad) {
    var z = Math.pow(10, Number(pad))
    return num <= z ? ((Number(num) + z).toString().substr(1)) : num
}
```