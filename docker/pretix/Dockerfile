FROM pretix/standalone:stable

USER root

ENV IMAGE_CRON_DIR="/image/cron" \
    IMAGE_CONFIG_DIR="/image/config"

ADD files /image
COPY crontab /tmp/crontab

RUN mv /image/supervisord/crond.conf /etc/supervisord/crond.conf && \
    pip install crontab && \
    pip install crontab && \
    chmod +x $IMAGE_CRON_DIR/cron.py && \
    touch /var/log/crond.log && \
    chown pretixuser:pretixuser /var/log/crond.log && \
    chmod 644 /var/log/crond.log && \
    chown -R pretixuser:pretixuser /etc/nginx /var/log/nginx /var/lib/nginx /run/nginx || true

USER pretixuser

EXPOSE 443

ENTRYPOINT ["pretix"]
CMD ["all"]