### Prepared by: Jonas Schumacher, Daniel Wynalda, Tyler Paquet, Kathryn Cook, Barack Obama 

## Abstract
Feature recognition, a major field of study in artificial intelligence, is becoming more and more widespread in today's societies. Internationally, commercially, privately, and governmentally, machine learning is used to analyze digital images and video to identify symbols, shapes, and identities often better than humans themselves. This application has use in a myriad of industries-- security (facial, optical, fingerprint recognition), augmented reality, image searching, spam detection, medical diagnosis, facial tagging (e.g. Facebook photos),  motion sensing (video games), and more. For this capstone, we focused on the application of machine learning for facial recognition. 

> Are we assuming the audience already knows what artifical intelligence is? Otherwise we can add some background explanation here. 

The _~~Nifty Racist Robot~~_ ... _~~Obviously-Not-Racist Human Attribute Identifier~~_ ... _~~Whore Ally~~_ ... _Who Really_ is our endeavor to make use of these concepts. Using pattern recognition and computational learning theory, we have created a series of neural networks that analyze a human portrait for recognizable features, each classifier/network trained to identify one type of feature. This type of a system could be useful in many applications, including facial profiling for law enforcement, security, or voter fraud elimination. We set out to learn, understand, and apply machine learning to a very realistic problem. With our final system, a user can visit a web application, upload a portrait of their choosing, and our system will pass that image to a server, then send it through a series of classifiers that will analyze it for gender, ethnicity, and age features to the best of their ability. They will then report the results to the user in a meaningful and understandable way. Overall, we were decently successful. 

## Introduction

Users initially visit our hosted client, hosted on Heroku (a cloud platform as a service) at https://whoreally.herokuapp.com/, whereupon they will have the option to select a portrait from their file system. This photo is then uploaded and passed to our server, also on Heroku, via carrier pigeons.
 
> @Jonas I'm just reading your slack messages now about changing to separate sites and repos, so as soon as I post this I'll take a look and modify this a bit. Feel free to change all these explanations as you will, since you probably understand them best. 

The system returns a JSON response to the server that displays each feature the image was analyzed for and the system's classification of it. Though its classifications are in no way guaranteed to be correct, the current training has them at an acceptable level of accuracy. The possibility of significantly increasing our training and algorithms to reach excellent levels of accuracy gives us excellent possibilities for future development of this project. 
Our system can be depicted graphically in the following diagram.
The entire system organization can be visualized in the following diagram (Figure 1). 
 
> I have a created a diagram much like the one in the example final report provided to us, but it is currently very wrong since we've changed the structure and hosting sites quite a bit since we've made it. As soon as we have all our repos and sites officially figured out, I'll finish it up and insert the picture here. Or make it available somewhere where you guys can change it too. 

# ~~Who Really?~~  Neo-Mesozoic Octopus Classifier & Online Dating Service

## Classifiers and Training, Tooling

> @Jonas @Tyler, would you like me to fill this out or would you like to fill this section out yourselves since you have the most experience on this section of the project? Either is fine with me, but if I do it I'll need you two to read it over and check it thoroughly for accuracy, haha

## Performance and Security

> ..... Did we take this into account at all? If not, we can think of some ways to ensure users do not upload viruses or corrupted images. Heroku and GitHub probably also have some documentation we can reference on their security measures so we can assure our users that the websites we host our product on are reliable and safe. We should also probably add a disclosure that any uploaded images are not going to be saved, and will not be used for any purpose other than analysis for features and then the images will be discarded. 

## Web Applications and Deployment Methods

> I will add this once I coordinate with Daniel and Jonas on how we officially want all the individual sections to work together, between Forge, Heroku, and GitHub. As well as once we decide how we officially want the client facing site appearance to look like. 

##  Software Engineering Code of Ethics and Professional Practice

During our development of this project we chose eight different principles from the SECEEP to keep in mind and place specific emphasis on. While our success rates vary, having this document to reference and having standards to hold ourselves to assisted us in creating something we are proud of. 

**Principle 2.01.** _Provide service in their areas of competence, being honest and forthright about any limitations of their experience and education._

> We should add an acknowledgement to the website saying that we are in no way experts and this software is not entirely reliable due to our inexperience, lack of professional assistance, and the fact that it was merely a school project. A disclaimer, of sorts. 

Team _Who Really?_ chose to pursue a project in which we had decent knowledge it but what could in no way be considered expertise in order to advance our skills and learn how to produce a product of value that we didn't already know how to make. We made sure our services had potential applicable use in real-world situations, and made sure to add a disclaimer on our client facing site to our users so they would be aware of our limitations in experience and education.

**Principle 3.02.** _Ensure proper and achievable goals and objectives for any project on which they work or propose._

Once our team adjusted to using ZenHub and SCRUM project development, we were able to set reasonable objectives and goals and typically meet our self proposed deadlines. When we were unable to, we discussed said failures with each other and our superiors and collectively came up with an adjusted plan in order to still finish a worthwhile product with reasonable amounts of effort and usefulness. Adaptability was key, and we learned our own limitations in both knowledge, time, and communication. 

**Principle 3.10.** _Ensure adequate testing, debugging, and review of software and related documents on which they work._

Team _Who Really?_ used incremental testing to find problems and bugs early on, rather than creating the project and bug fixing after potential completion. This saved us valuable time and, we believe, is a wise for of development. We also had various peers test use of the website and their own portraits to gain unbiased opinions on our product and help us identify problems we personally might not have noticed due to over-familiarity with the project. 

> I say we had our friends test this even though we haven't yet. I'm going to have my roommates test this and give me their opinions. Feel free to have other people you guys know do the same!!!

**Principle 5.02.** _Ensure that software engineers are informed of standards before being held to them._

In our prospectus, before even beginning any work on this project, we read through the Software Engineering Code of Ethics and Professional Practice to familiarize ourselves with the standards we need to hold ourselves to and chose eight of them to place specific emphasis on, described both in the prospectus document found on the wiki `insert link to the prospectus wiki page` and in this final report. 

**Principle 7.02.** _Assist colleagues in professional development._

Only two of our team members had had any knowledge or experience with machine learning prior to this project, at least one of us had zero experience hosting web servers non-locally, and none of us were experts in web development or applications. Through this project we all were able to help each other learn and grow, patiently explaining and teaching so we all could reach our best potential. ✨✨✨✨✨✨ GOLD STARS FOR EVERYONE ✨✨✨✨✨✨✨✨✨

**Principle 7.03.** _Credit fully the work of others and refrain from taking undue credit._

We plagiarized literally everything.

**Principle 7.08.** _In situations outside of their own areas of competence, call upon the opinions of other professionals who have competence in that area._

> Guys what informative websites and tutorials did we use? We should list them here and what we specifically gained from each one. 

**Principle 8.04.** _Improve their understanding of the software and related documents on which they work and of the environment in which they will be used._

Holy shit we learned so much. We hate Docker. We love python. We like Flask, but ended up not using it and using gunicorn instead. Heroku is pretty swell, and Forge is splendid for static web hosting with no server backend. Machine learning is the bees knees. Keras and Tensorflow make image processing and training hella easier. This section sounds very unprofessional but I want to know what other platforms and software we used before I finish this section. 

## Teamwork  Reflections

We can confidently say that this project was excellent in helping us in technical growth and professional software developers. We have gained both knowledge of and ability to work with neural networks and machine learning. Those of us who were only familiar or decent with Python have become much more comfortable and adept at using it. 
Working as a team distributed across the globe was a challenge that we didn't fully comprehend, but we learned to adapt to. When you can't meet your teammates in person, and have to work with a six hour time difference, one is forced to adapt their work habits and communication methods accordingly. This challenged us to become more adaptable, work on being appropriately communicative, and work outside our standard comfort zones. Challenges like these are inevitable once we take jobs in the workforce and the experience has overall been a positive one in regards to its effects on our futures. 

We build both a command line user interface for our application, as well as a web-hosted, more human readable one accessible from a browser and more suited to the less technically literate. 

### Personal Reflections (I did these for you guys, you're welcome. I'm only helping.)

#### *Jonas*

This project sent me, Jonas Merlin Calypso McDuff Poseidon Frank-Walter Steinmeier Schumacher III, on a personal quest of self-discovery and epic adventure. I, in fact, did not write any code for any of this project. I discovered it, written with golden ink on ancient papyrus. I found these writings in a sacred chest buried under a dungeon in an old castle covered in ivy on an island. A blessed, sunny island, Surrounded by mist in the middle of a lost lake that one can only find if one wanders down a path through a shady wood in eastern Poland between two monstrous evil volcanoes following a sparkling unicorn that can be summoned by rapping The Draedle Song under a full blue moon. I gift it to the world, the most useful, the most interesting, the most valuable gift as a token of my eternal servitude to the betterment of our society and as a symbol of my eternal friendship with Her Majesty Kathryn, and her knights Sir Tyler and Sir Daniel. 


#### *Daniel*
I came to America in 1879, determined to start again after my discouraging failings at my self-start business ventures in my motherland Africa. Apparently, Ethiopia is not the proper climate to invest in an arctic zoo. Nor was I able to make any profit with my personal essential oils pyramid scheme. I heard of the great land of ‘Merica, so I left my homeland filled with hope, and came to the thriving metropolis of Allendale, MI, USA. Here I have started again. Renewed. Invigorted. Inspired. With this project, I have revolutioned all of modern technology, and I shall have the means to return to Africa, the home country, and, finally, bless those rains. 

#### *Tyler*
The business-centered, global, and societal benefits of this equity invested enterprise are authoritatively distinctive and economically sound. My goal-oriented contribution and interactive leadership skills were nothing short of principle-centered excellence. With this robust and synergistic technology, we can professionally deliver stand-alone vortals and holisticly scale best-of-breed outsourcing. While this top-of-the-line software monotonically parallels real-time client-based scenarios, our virtual products and web-enabled meta-services allow consumers to personally create scalable methodologies and authoritatively morph orthogonal convergence. Our end product is nothing short of optimal equity invested technology. All thanks to me. 

#### *Kathryn*
I went into this project assuming there was nothing I could learn from it, as presumptuous as that sounds. I had a stable, enjoyable, and appropriately challenging internship that I was thriving in, an offer for a full time position once I finished said internship, and every other class for the major completed. This project though was a real knock upside the head for me, and one I very much needed. It has taught me the true and very significant importance of communication, division of labor, and personal responsibility. A person needs to do what they have to to be contactable, responsible, and worth their salt. Though this project I have discovered that I am pretty bad at prioritizing multiple majorly important and time consuming areas of life, and that is something I am working on now and will continue to work on for a long time to come. I learned a lot of this the hard way, but I *can* say I have learned it. When in a group, the importance of communication when you are going through personal things so your teammates aren’t left in the lurch, and quite frankly communication in general, cannot be underestimated. 
Additionally, I have refreshed all of my knowledge on machine learning (with an emphasis in facial biometrics), greatly improved my knowledge regarding web hosting on local machines and external sites, web development and networking, and use of GitHub and project management software. Turns out I had a lot to learn from this class after all. 


## Conclusion 

~~I like cheese.~~ [Insert appropriate conclusion here once we have all the rest of the report accurately filled out appropriately.]