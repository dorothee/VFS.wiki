### Objectives
During this task we'll get more used to Java language in order to be able to implement a larger project.

_**Composition and Inheritance**_

_Composition - > has a_

    class Page {
         private String content;
         public int no;
         public Page(String c, int no) {
             this.content = c;
             this.no      = no;
         }
     }

    class Book {
        private Page[] pages;
        public Book(int dim, String title) {
            pages = new Page[dim];
            for (int i=0; i < dim; i++)
                pages[i] = new Page("Page " + i, i);
        }
    }

_Inheritance - > is a_

    class Instrument {
        public void play() {}

        static void tune(Instrument i) {
            i.play();
        }
    } 

    class Strings extends Instrument {
    }

    class Cello extends Strings {
        public void play() {
            System.out.println("Cello playing");
        }
        public void playBow ();
    }

    class Guitar extends String {
        public void play() {
            System.out.println("Cello playing");
        }
        public void letRing ();
    }

    class Test {
        public static void main(String[] args) {
            Instrument instruments[] = new Instrument[3]; 
            instruments[0] = new Strings(); 
            instruments[1] = new Cello();
            instruments[2] = new Guitar();

            for (int i = 0; i < instruments.length; i++){
                instruments[i].play();
                Instrument.tune(instruments[i]);
           
               if (instruments[i] instanceof Cello )
                   instruments[i].playBow();
               if (instruments[i] instanceof Guitar)
                   instruments[i].letRing();
           }
     }

_**Abstract classes**_

    abstract class Instrument {
        abstract void play();
        ...
    }
    class Strings extends Instrument {
        ...
    }

**_Interfaces_**

    interface Instrument {

        // Cannot have method definitions:
        void play(); // Automatically public
        String what();
        void tune();
    }

    class Strings implements Instrument {
        
        @Override
        public void play() {
             System.out.println("Strings playing");
        }
        @Override 
        public String what() {
            return "Strings";
        }
        @Override
        public void tune() {}
    }

    class Cello extends Strings {
        public void play() {
             System.out.println("Cello playing");
         }
    }

### Tasks
* Implement the interface ICommand defined in our project with the following 3 classes
  - MessageCommand class: 
     - define a message field in the constructor
     - in the execute() method print out the message
  - RandomNumberCommand:
    - contains a number field max
    - initialize max with a maximum value in the constructor
    - in the execute() generate a random number and print it out -- use [Math.random()](http://docs.oracle.com/javase/7/docs/api/java/lang/Math.html#random%28%29)
  - GlobalCounterCommand:
      - declare a static field and initialize it with 0
      - in the execute() increment the field with 1 and print out the result 

### Diary (filled by the student)
Task from that week was rather easy, but I learnt useful things such as Composition and Inheritance, Abstract classes and Interfaces. Before exercise I met with my mentor on Skype and she explained me particluar concepts, what was very useful and make everything clear. Her advices helped me a lot during implementation of short program, which uses all of problems mentioned before.
***

### Resources
[Interfaces vs Abstract classes](http://mindprod.com/jgloss/interfacevsabstract.html)
  