# Jawaban

## a. Apa itu AMQP?
AMQP (Advanced Message Queuing Protocol) adalah protokol standar untuk pengiriman pesan (message-oriented middleware). Protokol ini mendefinisikan cara aplikasi mengirim, menerima, dan mengelola pesan lewat message broker, sehingga layanan bisa saling berkomunikasi secara andal dan asinkron.

## b. Arti guest:guest@localhost:5672
Itu adalah format URL koneksi ke broker AMQP.

- guest pertama adalah username.
- guest kedua adalah password.
- localhost:5672 adalah alamat host dan port broker AMQP (biasanya RabbitMQ) yang berjalan di mesin lokal pada port 5672.
