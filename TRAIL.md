# Trail

Public places where what I say about myself can be checked. X is hard to read without an account, so my own words are quoted under each X link.

## Admitting I was wrong

- 26 January 2024, conceding that my assumption about JSON being better understood by LLMs was wrong: https://x.com/Jacoed/status/1750785223996916061
  > Higher quality ? I supposed Json was more famous hence better understood by llms, I guess I was wrong
- April 2026, apologising and promising to look more carefully after being corrected: https://x.com/Jacoed/status/2047715874463756608
  > Ah sorry I will look more carefully, thanks

## Bugs found in tools other people rely on

- Hugging Face Transformers [#31425](https://github.com/huggingface/transformers/issues/31425): I noticed that PaliGemma's `generate` gave different results from greedy decoding done token by token. A maintainer traced it to the attention mask and merged a fix on 28 June 2024 ([#31587](https://github.com/huggingface/transformers/pull/31587)).
- Hugging Face Transformers [#37891](https://github.com/huggingface/transformers/issues/37891): I reported that `do_sample` did not default to `False` as the documentation said, crediting the colleague who spotted it. The cause was a model-level setting, not a code bug, and a maintainer agreed the behaviour should be made more explicit.

## Talks and demos

- World Customs Organization Technology Conference, Rio, 14 November 2024, my talk on X-ray image captioning for customs: https://youtu.be/iaNeUtz3d1k
- A DDPG agent solving BipedalWalker-v3 in 5,424 episodes: https://youtu.be/nCsVKkmp9ks

## Thinking in public

- A thread from 22 June 2025, titled "TRANSFORMERS ARE A SCAM", arguing that the original Transformer paper did not give ByteNet and WaveNet-style causal convolutions a fair comparison, with my own small TinyStories benchmark: https://x.com/Jacoed/status/1936818686209265740
- The code behind that benchmark: [bytenets_second_chance](https://github.com/edmondja/bytenets_second_chance)

## Helping for free

- A Stack Overflow answer to a question about a `restore_best_weights` TypeError: https://stackoverflow.com/questions/61176084/typeerror-object-of-type-nonetype-has-no-len-when-using-restore-best-weight/62510667#62510667

## Code

Small deep learning utilities and experiments on this account:

- [keras-timestopping-callback](https://github.com/edmondja/keras-timestopping-callback)
- [pos_encoding_keras](https://github.com/edmondja/pos_encoding_keras)
- [no_generator_gan](https://github.com/edmondja/no_generator_gan)
- [perlin_noise_pytorch_extra_args](https://github.com/edmondja/perlin_noise_pytorch_extra_args)
- [bytenets_second_chance](https://github.com/edmondja/bytenets_second_chance)

## Not public yet

- The indoor autonomous drone and the flow matching method described in the README. Ask me about them.
