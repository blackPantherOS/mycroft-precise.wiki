Here's a comparison of similar hotword detection technologies:

[//]: # "Note: Edit table using http://truben.no/table/"
[//]: # "============================ Table Start =================================="

|   | Open Source | Accurate | Languages | Model Trainer | Commercial Use | GitHub |
| - | ----------- | -------- | --------- | ------------- | -------------- | ------ |
| **Precise** | ![Yes][yes] | ![Yes][yes] | Python | [Open Source Script][precise-train] | Permitted | [MycroftAI/mycroft-precise][precise-github] |
| **Snowboy** | ![No][no] | ![Yes][yes] | Node, Java, Python, GO, Perl, iOS, Android | [Web API][snowboy-train] | [License Fee][snowboy-license] | [Kitt-AI/snowboy][snowboy-github] |
| **Porcupine** | ![No][no] | ![Yes][yes] | C, Python, Android | [Closed Binary][porcupine-train] | [License Fee][porcupine-license] | [Picovoice/Porcupine][porcupine-github] |
| **PocketSphinx** | ![Yes][yes] | ![No][no] | Almost all | [Open Source Script][pocketsphinx-train] | Permitted                                                                                                   | [cmusphinx/pocketsphinx][pocketsphinx-github] |

[//]: # "============================= Table End ==================================="

[open-source]: https://images2.imgbox.com/ef/76/SevHcNcX_o.png
[closed-source]: https://images2.imgbox.com/5b/24/h1uct6GA_o.png
[yes]: https://images2.imgbox.com/c7/63/UVtCmPfa_o.png
[no]: https://images2.imgbox.com/99/47/lm3vjOzO_o.png
[precise-train]: https://github.com/MycroftAI/mycroft-precise/wiki/Training-your-own-wake-word
[precise-github]: https://github.com/MycroftAI/mycroft-precise

[snowboy-train]: http://docs.kitt.ai/snowboy/#restful-api
[snowboy-license]: https://github.com/Kitt-AI/snowboy/blob/master/README_commercial.md#evaluation-license-faq
[snowboy-github]: https://github.com/kitt-ai/snowboy

[porcupine-train]: https://github.com/Picovoice/Porcupine/tree/master/tools/optimizer
[porcupine-license]: https://github.com/Picovoice/Porcupine#license
[porcupine-github]: https://github.com/Picovoice/Porcupine

[pocketsphinx-train]: https://cmusphinx.github.io/wiki/tutorialam/
[pocketsphinx-github]: https://github.com/cmusphinx/pocketsphinx