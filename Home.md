I generally supervise projects in machine learning and artificial intelligence. At the moment I am particularly interested in the following topics: 
* conversational AI with Amazon Alexa; 
* explanations, fairness and trust in machine learning; 
* combining logical reasoning and machine learning; 
* music-based projects. 

In addition I can co-supervise projects in collaboration with other departments; a selection provided by colleagues is given below. 

## Machine learning to recognise cadences in medieval liturgical chant (with Prof Emma Hornby, Dept of Music)

This dissertation project is concerned with finding patterns which help us to understand medieval liturgical chant.  A chant consists of Latin text set to a single line of music, but, in the cases we are researching, the musical symbols (“neumes”) cannot be decoded in enough detail to allow us to sing the melodies.  However, the notation is very rich, and much can be learnt from the grammatical use of the neumes, and the way the larger neumes are built from smaller components.

The question here is whether a machine can learn to identify the musical cadences in the chants, either from the musical notation alone, or, more likely, in conjunction with analysis of the Latin text.  We have a database of chants captured in a machine-readable form, currently containing approximately 620 chants, consisting of 62000 neumes.  Some of these have been analysed fully to identify cadences, resulting in a few hundred known cadences.  In time we expect the number of chants in our database to grow to ten thousand or more, making machine analysis very valuable.

There are three parts to the problem, which could be treated separate exercises for different students, or could be one big project:

1.	Some known patterns of neumes indicate cadences; it would be a straightforward programming task to implement the rules and use them to generate candidates which, after manual checking, could be added to the set of known cadences.
2.	Cadences in the music occur at phrase ends in the Latin text.  These must coincide with word boundaries, of course, but a deeper grammatical analysis of the text could greatly limit the places where cadences might be found.  This is discussed further below.
3.	Using manually identified cadences as examples, and using the text structure, can an algorithm learn to recognise those patterns of neumes which suggest cadences?  Outputting a description of the inferred patterns is as important as being able to point to the cadences.

Text analysis might be based simply on parts of speech (e.g. a preposition frequently indicates the start of a new phrase; a new sentence always does).  A fuller parsing of the Latin might be used to identify phrases more reliably.  In either case, it has the advantage, from a machine learning point of view, that automatic recognition of these parts of speech can be trained by using Latin from sources other than the chant manuscript, potentially allowing several orders of magnitude more data to be used than we have available in our chant database.  A few peculiarities of Iberian Latin would need to be taken into account when using other sources, the most prominent being the unconventional use of “b” interchangeably with “v” (which could easily be handled by treating them as the same letter).  The chant texts are mainly from the Bible, particularly the Psalms.
For the chants in our database, either the student or we would need to provide a means to extract (for the student’s program) the text divided into words and syllables, and the sequence of neumes attached to each syllable (These are of course sitting in our database).  Also, the student or we would need to provide an interface which would allow a proposed cadence to be displayed, and optionally let the user say “yes” or “no”, so that the example could be added to training data for future use. This would also be fairly straightforward.

We have one or possibly two MA students, and one undergraduate, interested in writing their dissertations in this area this year, and we would be delighted to throw them at the musicological end of the same problem(s).
