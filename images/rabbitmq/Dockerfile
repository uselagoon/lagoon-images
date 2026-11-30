ARG LOCAL_REPO
FROM ${LOCAL_REPO:-lagoon}/commons AS commons
FROM rabbitmq:3.10.25-management-alpine

LABEL org.opencontainers.image.source="https://github.com/uselagoon/lagoon-images/blob/main/images/rabbitmq/Dockerfile"
LABEL org.opencontainers.image.description="RabbitMQ image optimised for running in Lagoon in production and locally"
LABEL org.opencontainers.image.title="uselagoon/rabbitmq"
LABEL org.opencontainers.image.base.name="docker.io/rabbitmq:3-management-alpine"

ARG LAGOON_VERSION
ENV LAGOON_VERSION=$LAGOON_VERSION

ENV LAGOON=rabbitmq

RUN apk add --no-cache \
        rsync \
        tar

ENV RABBITMQ_DEFAULT_USER='guest' \
    RABBITMQ_DEFAULT_PASS='guest'\
    RABBITMQ_DEFAULT_HA_PATTERN='^$'\
    RABBITMQ_DEFAULT_VHOST='/'

COPY --from=commons /lagoon /lagoon
COPY --from=commons /bin/fix-permissions /bin/ep /bin/docker-sleep /bin/wait-for /bin/

ARG RABBITMQ_DELAYED_MESSAGE_EXCHANGE_VERSION=3.10.2
# Upstream release tags are mostly v-prefixed (e.g. v4.2.0) but asset filenames are not
RUN wget -P /plugins "https://github.com/rabbitmq/rabbitmq-delayed-message-exchange/releases/download/${RABBITMQ_DELAYED_MESSAGE_EXCHANGE_VERSION}/rabbitmq_delayed_message_exchange-${RABBITMQ_DELAYED_MESSAGE_EXCHANGE_VERSION#v}.ez" \
    && chown rabbitmq:rabbitmq /plugins/rabbitmq_delayed_message_exchange-* \
    && rabbitmq-plugins enable --offline rabbitmq_delayed_message_exchange rabbitmq_prometheus;

# Copy startup schema with vhost, users, permissions and policies
COPY definitions.json /etc/rabbitmq/definitions.json
RUN fix-permissions /etc/rabbitmq/definitions.json

# Copy a custom entrypoint
COPY cluster-rabbit.sh /
RUN fix-permissions /cluster-rabbit.sh && chmod +x /cluster-rabbit.sh

ENTRYPOINT /cluster-rabbit.sh
