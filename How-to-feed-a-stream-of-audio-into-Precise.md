Sometimes you want to run precise on a stream of audio that comes from a source other than the microphone. To do this, we'll need to write a little Python code. The basis is using Precise's `ReadWriteStream` to transfer data between the source of the data and Precise's engine. Here's the code to do it:
```python
stream = ReadWriteStream()
runner = PreciseRunner(
    PreciseEngine('.venv/bin/precise-engine', 'my-model.pb.or.net'),
    stream=stream, on_activation=lambda: print('Activated!')
)
runner.start()
```
As you can see, there's a constructor argument that we use to pass in the `ReadWriteStream`. Now you can get your bytes from the source of your data and pass them in like this:

```python
while True:
    audio_chunk = read_bytes_from_network()  # Example data: b'\xx\a0\22\26\46\c5\d5\f0'
    stream.write(audio_chunk)
```

If you want to stream the audio over a network using sockets, you can use [this Precise server-client code here](https://gist.github.com/MatthewScholefield/e842d9af5a10b5c9e96ea1a07d12e4dc). This will allow you to run the server once with multiple clients and listen for the wake word on each input stream.