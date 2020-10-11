[__TOC__]

#Docker Machine EC2
docker-machine create --driver amazonec2 --amazonec2-region {region|sa-east-1} --amazonec2-instance-type {size|"t2.micro"} --amazonec2-open-port {port}  --amazonec2-open-port {port} {image_name}