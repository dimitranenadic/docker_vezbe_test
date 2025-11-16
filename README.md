## Zadatak 15
docker pull postgres:15.6

## Zadatak 16
docker run --name baza -e POSTGRES_PASSWORD=sifra -d postgres:15.6 

## Zadatak 17
docker run -d  -e POSTGRES_PASSWORD=sifra -v C:\Users\Win11\workspace\202526_OAS_GI_VP_VEZB_DOCKER_NENADIC_DIMITRA\folder_postgres:/var/lib/postgresql/data postgres:15.6 

## Zadatak 18
docker exec -it baza psql -U postgres -c "CREATE USER app WITH PASSWORD 'app123';"

## Zadatak 19
docker container stop baza
docker ps
###baza nije na listi aktivnih

## Zadatak 20
docker run --name baza1  -e POSTGRES_PASSWORD=sifra  -e POSTGRES_HOST_AUTH_METHOD=trust  -d postgres:15.6

## Zadatak 21

