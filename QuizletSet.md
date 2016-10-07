A QuizletSet holds the basic information for a set created in Quizlet. It is created through a String with the contents of a JSON retrieved using the Quizlet API. 

## Attributes
### String title
The title of the set obtained from the Quizlet API. The most user-friendly way to identify a QuizletSet. This is a required attribute and may never be never blank. Defined in the constructor.

`String title = jsonOb.getString("title");`

### String description
The description of the set obtained from the Quizlet API. This is an optional attribute and may be left blank. Defined in the constructor.

`String description = jsonOb.getString("description");`

### String URL
The URL of the set obtained from the Quizlet API. This is a required attribute and may never be left blank. Defined in the constructor. Always starts with `https://quizlet.com/`. Although the value consists of a valid URL, the value is in a String for reasons such as concatenation. 

`String URL = "https://quizlet.com" + jsonOb.getString("url");`

### String id
The ID of the set obtained from the Quizlet API. This is a required attribute and may never be left blank. Defined in the constructor. Although the value consists of numbers, the value is in a String for reasons such as concatenation. 

`String id = jsonOb.getString("id");`

### int termCount
The number of terms in the set obtained from the Quizlet API. This is a required attribute and may never be left blank. Defined in the constructor. The term count will always be equal to the lengths of both `ArrayList<String> terms` and `ArrayList<String> definitions`.

`termCount = Integer.parseInt(jsonOb.getString("term_count"));`