## Rationale

I'm getting into this project without a lot of prior experience with Flask, and no experience with NLP or AI libraries. I'm not proficient in Python either. I do believe that I can pick things up as necessary for the project and keep moving.

Here's my rationale for choosing the tools/libraries I did, and any design decisions I've made.

#### Project Idea

Text processing was one of the sample cases listed in the requirements and was definitely the one with the lowest entry barrier. The focus of this project is not the AI feature attached, but rather the design and details of the backend. The AI feature is meant to merely be something that can be swapped out later and replaced with another, writing another interface layer for it.

#### Text Analysis API

There were a few options I'd considered for the library to use.
- Amazon Comprehend (I've wanted to work with EC2 instance and pick up some AWS knowledge along the way)
- Google Cloud NLP (It seemed like a great way to get started with Google services, transitioning to Google Gemini API later)
- Apache OpenNLP (It's Open source, but has a higher learning curve)
- NLTK (It's great in all senses but I didn't want to work with a toolkit right now. This was a close second option)
- TextBlob (This is the final choice)
- PyTorch (It's a great choice, but lacks community, according to an old article.)

I've followed an article from 2022, knowing there'd be better support, with devs already facing the challenges I've faced, not too long ago.



