# uml-code
class Question {
  String title;
  List<String> chioces;
  String goodChoice;
Question{
  required this.title,
  required this.chioces, 
  required this.goodChoice,
}
};
class Anwser {
  String AnwserChoice;
  bool isGoodAnwser;
Anwser{
  required this.AnwserChoice,
  required this.isGoodAnwser,
}};
class Quiz {
  String Anwser;
  int getScore;
Quiz{
  required this.Anwser,
  required this.getScore,
}}; 
