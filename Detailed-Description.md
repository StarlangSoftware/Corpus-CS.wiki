+ [Corpus](#corpus)
+ [TurkishSplitter](#turkishsplitter)

## Corpus

Bir derlemi hafızaya atmak için

	a = Corpus("derlem.txt");

Bu derlem eğer noktalarla bölünmüş fakat cümlelere bölünmemiş ise

	Corpus(string fileName, SentenceSplitter sentenceSplitter)

Bu derlemin içinde Türkçe dışında cümleler de varsa, onları elimine etmek için

	Corpus(string fileName, LanguageChecker languageChecker)

Derlemdeki cümle sayısı

	int SentenceCount()

Derlemdeki i. cümle ise

	Sentence GetSentence(int index)

## TurkishSplitter

Türkçe . kurallarına göre cümlelere ayırmak için TurkishSplitter sınıfı kullanılır.

	List<Sentence> split(string line);
