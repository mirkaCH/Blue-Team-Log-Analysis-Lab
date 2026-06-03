services:
  blue-team-log-lab:
    build:
      context: .
      dockerfile: lab/Dockerfile
    volumes:
      - .:/lab
    working_dir: /lab
    command: python scripts/analyze_logs.py
