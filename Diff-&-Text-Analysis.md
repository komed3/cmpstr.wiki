This page documents the auxiliary features of CmpStr for **text analysis and diffing**. While not essential for the core [string comparison](./Similarity-Metrics) functionality, these utilities provide convenient, built-in solutions for common text processing tasks. Both tools are available without requiring additional dependencies.

## Text Analysis

The `TextAnalyzer` class provides a set of methods for extracting statistics and readability metrics from a given text. It is suitable for quick linguistic analysis, readability estimation, and text preprocessing.

### Instantiation

```ts
import { TextAnalyzer } from 'cmpstr';

const analyzer = new TextAnalyzer(`'This is a sample text. It contains several sentences.' );
```

### Basic Statistics

- `getLength()`  
  Returns the total number of characters in the text.

- `getWordCount()`  
  Returns the number of words.

- `getSentenceCount()`  
  Returns the number of sentences.

- `getAvgWordLength()`  
  Returns the average word length.

- `getAvgSentenceLength()`  
  Returns the average sentence length in words.

### Frequency Analysis

- `getWordHistogram()`  
  Returns a histogram (object) of word frequencies.

- `getMostCommonWords( limit = 5 )`  
  Returns the most common words, up to the specified limit.

- `getHapaxLegomena()`  
  Returns words that occur only once (hapax legomena).

- `getCharFrequency()`  
  Returns a histogram of character frequencies.

- `getUnicodeStats()`  
  Returns a histogram of Unicode blocks in the text.

### Word and Syllable Analysis

- `getLongWordRatio( len = 7 )`  
  Ratio of words with `length ≥ len`.

- `getShortWordRatio( len = 3 )`  
  Ratio of words with `length ≤ len`.

- `getSyllablesCount()`  
  Estimates the total number of syllables.

- `getMonosyllabicWordCount()`  
  Number of words with exactly one syllable.

- `getMinSyllablesWordCount( min )`  
  Number of words with at least `min` syllables.

- `getMaxSyllablesWordCount( max )`  
  Number of words with at most `max` syllables.

### Readability and Richness

- `getHonoresR()`  
  Calculates Honore's R statistic (lexical richness).

- `getReadingTime( wpm = 200 )`  
  Estimates reading time in minutes for the given words per minute.

- `getReadabilityScore( metric = 'flesch' )`  
  Calculates readability scores:
  - `flesch`: Flesch Reading Ease
  - `fleschde`: Flesch Reading Ease (German)
  - `kincaid`: Flesch-Kincaid Grade Level

- `getLIXScore()`  
  Calculates the LIX readability index.

- `getWSTFScore()`  
  Returns an array of four Wiener Sachtextformel (WSTF) readability scores.

### Other Utilities

- `hasNumbers()`  
  Returns `true` if the text contains any digits.

- `getUpperCaseRatio()`  
  Ratio of uppercase letters to total letters.

### Minimal Example

```ts
import { TextAnalyzer } from 'cmpstr';

const analyzer = new TextAnalyzer( 'The quick brown fox jumps over the lazy dog. 12345!' );

console.log( analyzer.getWordCount() );           // 9
console.log( analyzer.getAvgWordLength() );       // 3.888…
console.log( analyzer.getMostCommonWords( 3 ) );  // [ 'the', 'quick', 'brown' ]
console.log( analyzer.getReadabilityScore() );    // 98.8675 (Flesch)
console.log( analyzer.getLIXScore() );            // 4.5
console.log( analyzer.hasNumbers() );             // true
```

See results at _[OneCompiler](https://onecompiler.com/nodejs/43mmzjjsz)_