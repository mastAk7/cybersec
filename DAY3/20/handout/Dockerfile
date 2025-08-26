FROM ubuntu:24.04

RUN apt-get update && apt-get install -y socat

RUN useradd -ms /bin/sh bsnl
WORKDIR /home/bsnl

COPY ./variable ./
COPY ./flag.txt ./

RUN chown -R root:bsnl /home/bsnl && \
     chmod 750 /home/bsnl && \
     chmod 550 /home/bsnl/variable && \
     chown root:bsnl /home/bsnl/flag.txt && \
     chmod 440 /home/bsnl/flag.txt

EXPOSE 1925

CMD ["socat", "-T60", "TCP-LISTEN:2925,reuseaddr,fork,su=bsnl","EXEC:/home/bsnl/variable"]