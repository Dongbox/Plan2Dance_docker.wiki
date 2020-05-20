# Usage of Plan2Dnace
### Thanks for you use our system to make your own dance for MINI.
### And let us know how to use it. Go!
## 1.Docker Inside
```
docker exec -it p2d_backend bash
cd plan2dance
python3 Plan2Dance/run.py -m your_music_path [-p:your_entity_path_to_save]
```
If you get an error like "Cannot import Plan2Dace", please notice the knowledge of python hierarchy directory.
In this way, you should understand the structure of the Plan2Dance, about the music analysis, planning generation, etc.
> _music classifier -> music analysis -> planning generation ->script generation_

## 2.Docker outside
In this way, you just take attention to the container of p2d: p2d_backend, p2d_database
```
cd Plan2Dance_docker
docker-compose pull # Get the related images.
docker-compose build  # Build the images in "docker-compose.yml".
docker-compose up -d  # Start the container in the background. ("-d" means background)

# You also can use "restart stop ps" to manage all containers in this project. (In the home directory of project)
docker-compose restart
docker-compose start
docker-compose stop
docker-compose ps

# If you want to manage a single container like "p2d_backend",
docker [start restart stop inspect logs] p2d_backend
docker exec -it p2d_backend bash  # Enter the container.
```
Learn to use docker-compose and docker to manage your projects

***

## 3.Brief Introduction
* ### Consists
> Plan2Dace contains two containers: `p2d_backend`, `p2d_database`\
> `p2d_backend` consists of PLan2Dance system and Django service.\
> `p2d_database` is mysql

* ### Relate to your physical machine

> The default port of `p2d_backend` is `8081`, you can change it in  `docker-compose.yml`.\
> The default port of `p2d_database` is `3304`, also attention to the `docker-compose.yml`.\
> Warning: do not change the project's ports\
> For example `3304:3306`, please only change the `3304` and retain the `3306`\
> Cause the Django will connect to MySQL using `3306`\
> `docker-compose` will default make a new network to our project, the port `3306` is face to this network and it will not influence your local network port. 