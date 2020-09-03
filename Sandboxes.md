# Sandboxes

Sandboxes are the basic unit of encapsulation, essentially serving as namespaces. Any service and variable declared in a sandbox is tied to it, and cannot be used in other sandboxes.

```
sandbox my_sandbox

service my_service {
a = 7
}
service other_service {
b = a /*this is valid. b equals 7 */
}

sandbox other_sandbox

service other_service {
b = a /* this will not compile. a is not declared */
}
```

Sandboxes contain file blocks, map blocks, bind blocks, and service blocks.

[Files](https://github.com/ArgosOfIthica/scalu/wiki/Files) <br>
[Binds](https://github.com/ArgosOfIthica/scalu/wiki/Binds) <br>
[Maps](https://github.com/ArgosOfIthica/scalu/wiki/Maps-and-Events) <br>
[Services](https://github.com/ArgosOfIthica/scalu/wiki/Services) <br>

