Initial notes on how to use this.

What you need:

- a `.yaml` file configuring your course for a particular semester
- a text file with a sequence of topics

## Building a calendar page

Create a `Schedule` from the topics file and `.yaml` file

```scala
import edu.holycross.shot.coursecal._

val conf = "src/test/resources/coins.yaml"
val topics = "src/test/resources/coins.txt"

val sched = Schedule(topics, conf)
```
The schedule object can create a markdown page:

```
val md = sched.markdownCalendar
import java.io.PrintWriter("schedule.md"){write(md);close;}
```


## Structure of `.yaml` configuration

## Structure of topics file

- empty lines are ignored
- two types of content lines:  
    1. lines starting with one or more `#` are treated as (sub)section headings like markdown headers.  
    2. other lines are treated as the entry for a given day.

### Structure of header lines

The number of `#`s gives the level of the heading, just like markdown. Example:

    ## Part 2

defines a second-level heading with label `Part 2`

### Structure of day entries 

- may have up to two `#`-delimited parts:  the topic of the day; weekly notes or reminders
- the topic may include tags that are not parsed as part of the topic label, but associate a value with a day.  Defined tags at present are: `@none`, meaning "No class meeting this day."  

Example:


    First-year advising @none #
    [Introduction to course](assignment1)
    [Second-declension nouns](assignment2) # Quiz on Friday

In these three entries, the first entry has a tag indicating that class will not be held that day.  The second entry has only a topic for the day;  the third entry has both a topic for the and a reminder/note.


### Composite example


    ## Week 1
    First-year advising @none #
    [Introduction to course](assignment1)
    [Second-declension nouns](assignment2) # Quiz on Friday