What is clustering used for? You can launch the generation on several computers thanks to clustering!

In order to use clustering, you need access to an internet connection.

# Usage

The raytracer in clustering mode can be launched in two ways: main or worker.

There can only be one main and multiple workers. This is the main said we will give the scene configuration file.

To launch the raytracer in hand, you must first launch your workers. To launch a worker:
```shell
./raytracer worker <port>
```
It's network so you have to provide a **port**.

Keep port in mind to fill a config file on raytracer main computer.

**cluster.cfg**
```
workers = (
    {ip = "127.0.0.1"; port = 4242;},
    {ip = "127.0.0.1"; port = 4242;}
)
```
Fill one line by worker.


You can finally launch the main!
```shell
./raytracer config.cfg main
```