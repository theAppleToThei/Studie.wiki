A QuizletSet holds the basic information for a set created in Quizlet. It is created through a String with the contents of a JSON retrieved using the Quizlet API. 

## Attributes
### String title
The title of the set of obtained from the Quizlet API. The most user-friendly way to identify a QuizletSet. This is a required attribute and may never be never blank. Defined in the constructor.

`title = jsonOb.getString("title");`

### String description
The description of the set of obtained from the Quizlet API. This is an optional attribute and may be left blank. Defined in the constructor.

`description = jsonOb.getString("description");`

### String URL
The URL of the set of obtained from the Quizlet API. This is a required attribute and may never be left blank. Defined in the constructor. Always starts with `https://quizlet.com/`.

`URL = "https://quizlet.com" + jsonOb.getString("url");`