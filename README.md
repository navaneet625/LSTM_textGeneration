| Step                                                                       | Description                                         |
| -------------------------------------------------------------------------- | --------------------------------------------------- |
| Read raw text                                                              | load `.txt` file into a string                      |
| Clean / normalize                                                          | optionally lowercase, strip unwanted chars          |
| Build vocabulary                                                           | list of unique characters or tokens                 |
| Map char → index and index → char                                          | dictionaries `char2idx`, `idx2char`                 |
| Encode all text to integer sequence                                        | one long sequence of token ids                      |
| Split into train / validation                                              | e.g. first 90% train, last 10% val                  |
| Sliding window → input-target pairs                                        | sequence chunking with offset of 1                  |
| Wrap in Dataset / DataLoader                                               | batching, shuffling, etc.                           |
| Define model: embedding + LSTM + linear                                    | as in notebook                                           |
| Training loop: forward, compute loss, backward, clip grads, optimizer step |                                                     |
| Detach hidden states between batches                                       | to avoid backprop through entire history            |
| Evaluation on validation                                                   | no grad, detach hidden                              |
| Inference / sampling                                                       | seed a prompt, then generate character-by-character |
