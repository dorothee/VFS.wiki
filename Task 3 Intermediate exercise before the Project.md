# Objectives
During this task we'll get more used to Java language in order to be able to implement a larger project.

# Composition and Inheritance
## Composition - > has a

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
## Inheritance - > is a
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

# Abstract classes
    abstract class Instrument {
        abstract void play();
        ...
    }
    class Strings extends Instrument {
        ...
    }
# Interfaces
    interface Instrument {

        // Cannot have method definitions:
        void play(); // Automatically public
        String what();
        void tune();
    }

    class Strings implements Instrument {
        public void play() {
             System.out.println("Strings playing");
        }
        public String what() {
            return "Strings";
        }
        public void tune() {}
    }

    class Cello extends Strings {
        public void play() {
             System.out.println("Cello playing");
         }
    }

  