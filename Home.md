# SE I & II Roadmap

My opinion of what should be prioritized is focused around what is pertinent in getting a job as a Software Engineer at WP Engine. I think that's worth noting since different skillsets are going to be valued in different weights at other companies. Additionally, I personally subscribe to a philosophy around learning what is useful and making it interesting, not one of learning about whatever sounds interesting. So I'm leaving out any topics that I would consider unnecessary tangents or details.


## Starting Off

- **Strong familiarity with one programming language**
  - For SE I & II, one really only needs strong familiarity with a single programming language. Myself and most of WPE's interviewing team agree that translating your knowledge of programming from one language to another isn't difficult enough to fuss about, compared to other skillsets.
  - If a language of choice has not already been decided, I would recommend Python or Ruby (in that order), as they tend to have less boiler-plate and nuance, letting you get to the heart of learning programming. I am personally partial to Python, so the remainder of the example links within this article will reference Python resources.
  - By "strong familiarity", I roughly refer to the following topics:
    - Basic Syntax of the language (what you would learn from resources like Code Academy, [Learn Python the Hard Way](https://learnpythonthehardway.org/), or any other intro tutorial to a language.
    - A rough familiarity with what the Standard Library includes. For Python, see something like the "[Brief Tour of the Standard Library](https://docs.python.org/3/tutorial/index.html)".
    - Comfortability enough in the language to complete practice problems in your language.
      - A measurement for this could be something like being comfortable knocking out [level (kyu) 5-7 problems in CodeWars](http://codewars.com/kata) in your language. The goal would be that the more difficult level <=5 problems would be difficult due to the logic of the problems, not how to translate it into your language of choice. For a ready candidate, the level 6-7 problems should start to seem trivially easy.
      - Doing these problems not only serves as a way to practice with different features of your language, but also serves the practical purpose of keeping yourself in practice to perform well in the HackerRank and Whiteboard problems that you will need to face for your actual interviews.

## Getting Going

- **Understanding what API's are** and how one interfaces with them.
  - This doesn't have to include writing your own API, more-so playing around with a public one. For Python, I would expect you to have made a little practice program to hit a public API with [requests](http://docs.python-requests.org/en/master/) (the most popular Python HTTP library), parse some [JSON](https://docs.python.org/3/library/json.html) response, and do something with that information. Just printing out the parts you care about would be fine.
  - The goal is to understand and have practice with the extremely common, real-world idea of "some thing has information I need over there - I need to hit their API to get it".
- **Testing/Automation**
  - This bullet will get much longer for a QE position, obviously. For SE positions, we are interviewing for the following. For QE, the "should understand the ***ideas***" largely becomes "should have experience/practice with".:
  - Familiarity and practice with unit testing
    - You should be able to write unit tests that do not include mocks without much effort.
    - You should have familiarity and practice with your language's primary unit test library. For Python that would be [unittest](https://docs.python.org/3/library/unittest.html).
  - You should understand the ***ideas*** of the following. Experience/practice with them are bonus points:
    - Why tests are worth writing
    - Why something should be automatically running your tests
    - [The Testing Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) (the ideas around different scopes of tests)
    - Continuous Integration (working on a team of people writing code and how to make sure things are working when you are all making changes)
    - Continuous Deployment (the idea that your flow from commit -> live-in-production can be fully automated)
  - Familiarity with organized Local Development Environments
    - I don't necessarily care if you are using Docker or just virtual environments, but you should be doing something to be organizing your local development environment. Nearly every tutorial now-a-days is setting up a proper Requirements.txt (or your language's/tool's choice of the same). There's not much of an excuse, in my opinion, to not understand how to download things well for everyone on your team.
  - After covering these topics, there should start to be a clear ethos of "I should automate repetitive stuff I'm doing. I can write simple code to make writing my complicated code easier and safer." That's really the core of the other bullets above.
- **Big(O) and analyzing algorithmic complexity**
  - The main goal here is to just get the vocabulary to talk about algorithmic complexity and to understand what it means when I say "That solution is inefficient because it's O(n^2). It could be just O(n)." One should be able to measure and think about what it means for their program to be slow or bloated.
- **SOLID Principles**
  - For SE I & II, understanding each of these really well isn't necessary. I believe that one should know the basic ideas of OLID. However, time should definitely be spent on Single Responsibility. This one concept reaches through nearly everything we do in code. Variables, Functions, Classes, Services, Repos - from the bottom to the top, each piece should have a Single Responsibility.

## Proofing and Filling in the Gaps
- **Version control**
  - Should be Git for us. One should understand the value in keeping track of their changes as well.
  - Should understand the flow of making changes, committing them to version control, and pushing them up to shared repository.
  - Familiarity with GitHub should be included here. Also a familiarity with creating Pull Requests and reviewing someone else's code. Their knowledge with CI should clearly tie in here.
- **The basics of Agile, specifically Scrum**
  - The primary meetings, the importance of prioritization, and the importance of communication with a team.
  - The importance of, and ideally some practice with (could be mocked through practice interviews), gettin requirements from your stakeholders. One shouldn't just jump straight into some code for a given task - "Solve problems, don't just implement solutions." If I vaguely ask you to make a thing, often times the correct next step is to ask me for more details.
- **Docker**
  - Since I made this guide for getting a job at WP Engine, Docker should be included on the list. We use this extensively now-a-days, so you should go learn the basics. I would recommend at least practicing using Docker for your local development environment.