FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

# Добавили iostreams и date-time для Boost
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    libboost-system-dev \
    libboost-filesystem-dev \
    libboost-iostreams-dev \
    libboost-date-time-dev \
    libcrypto++-dev \
    libmysqlclient-dev \
    libluajit-5.1-dev \
    libpugixml-dev \
    libfmt-dev \
    libgmp-dev \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Создаем рабочую директорию сборки
WORKDIR /build
COPY . .

# Компилируем сервер
RUN mkdir build_dir && cd build_dir && \
    cmake .. && \
    make -j$(nproc)

# Переносим бинарник в финальную папку запуска
RUN cp /build/build_dir/tfs /build/tfs

EXPOSE 7171 7172

CMD ["./tfs"]
