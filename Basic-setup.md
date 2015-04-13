# Basic setup
1. call UI::init()
2. create styleRules and add them to style
3. create a new Ui object
4. add root view to ui
5. call ui->framerender->start()
6. ready!

```C++
int main(int argc, char** argv) 
{
   // init UI
   UI::init();


   // create headline style rule, add it to style
   StyleRule *headline = new StyleRule("#headline");
   Style::add(headline);

   // larger text with red color
   headline->textSize->set(19);
   headline->textColor->set("FF0000");


   // create ui (window width: 600 height: 800)
   Ui *ui = new Ui(600, 800, "Window title");

   // create and add root boxview
   Box *root = new Box();
   ui->setRootView(root);


   // create headline text
   // link it to #headline id style rule
   Text *text = new Text("#headline", "");
   text->text("I'm a simple headline!")
   
   // add text to rootBox
   root->add(text);


   // create window
   ui->frameRenderer->start();

   // do not close programm
   while (true) 
   { sleep(1000); }
}
```
