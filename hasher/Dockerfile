FROM ruby:alpine
WORKDIR /app
COPY . .
RUN apk add --no-cache build-base && gem install sinatra rackup puma webrick
EXPOSE 80
CMD ["ruby", "hasher.rb", "-o", "0.0.0.0", "-p", "80", "-e", "production"]
