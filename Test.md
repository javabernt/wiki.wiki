Bare sjekker ut detta greiene.

* halla

== Test ==

# jaså.
## artig.
** hm.. **

`System.out.println("Halla");`

[test](www.vg.no)

`<script src="https://gist.github.com/javabernt/d24ad89bf1957fe83b7f2f8132693c3a.js"></script>`

```kotlin
class MyView : View() {
    private val persons = FXCollections.observableArrayList(
            Person(1, "Samantha Stuart", LocalDate.of(1981,12,4)),
            Person(2, "Tom Marks", LocalDate.of(2001,1,23)),
            Person(3, "Stuart Gills", LocalDate.of(1989,5,23)),
            Person(3, "Nicole Williams", LocalDate.of(1998,8,11))
    )

    override val root = tableview(persons) {
        column("ID", Person::id)
        column("Name", Person::name)
        column("Birthday", Person::birthday)
        column("Age", Person::age)
        columnResizePolicy = SmartResize.POLICY
    }
}
```