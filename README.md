# tako-compose-fixture
Minimal fixture for Tako compose-from-repository regression tests.
Root has both compose.yaml (service `web`, whoami) and docker-compose.yml
(service `legacy`, whoami) to prove lookup order; sub/docker-compose.yml
(service `subweb`) proves an explicit compose path.
