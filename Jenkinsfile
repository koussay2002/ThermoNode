// =====================================================================================
//  Jenkinsfile ThermoNode — chaîne : BUILD -> ANALYSE STATIQUE -> TESTS -> PORTE SONARQUBE
//                                    -> PACKAGE -> DEPLOIEMENT (staging) -> PROMOTION (flotte pilote)
//  Modèle à compléter (TP 5). Chaque TODO est une étape du TP ; chaque porte doit être bloquante
//  et prouvée par une injection de défaut (build rouge) puis un retrait (build vert).
// =====================================================================================
pipeline {
  agent none
  options { timeout(time: 60, unit: 'MINUTES'); disableConcurrentBuilds(abortPrevious: true) }
  environment {
    NEXUS   = 'http://nexus:8081/repository/thermonode-raw'
    DOCKER_HOST_IP = 'host.docker.internal'          // la VM vue depuis le conteneur Jenkins (ports publiés par Compose)
  }
  triggers { pollSCM('H/2 * * * *') }               // la VM est derrière un NAT : pas de webhook entrant, on interroge la forge

  stages {

    // ---------- 1. SOURCE ------------------------------------------------------------------
    stage('Checkout') {
      agent any
      steps {
        checkout scm
        script { env.VERSION = sh(script: 'git describe --tags --always --dirty', returnStdout: true).trim() }
        stash name: 'src', useDefaultExcludes: false
      }
    }

    // ---------- 2. BUILD -------------------------------------------------------------------
    stage('Build') {
      agent { dockerfile { filename 'ci/Dockerfile.build' } }          // image de build versionnée
      steps {
        unstash 'src'
        sh 'mkdir -p reports && make -C firmware clean build'          // -Wall -Wextra -Werror : porte 0 avertissement
        sh 'make -C firmware cross'                                    // compilation croisée Cortex-M0+
        sh 'make -C firmware size-check'                               // porte budget mémoire ENF-03
      }
    }

    // ---------- 3. ANALYSE STATIQUE ----------------------------------------------------------
    stage('Static analysis') {
      agent { dockerfile { filename 'ci/Dockerfile.build' } }
      steps {
        unstash 'src'
        sh 'mkdir -p reports && make -C firmware static'               // -> reports/cppcheck.xml (constats : 0 attendu)
        sh 'python3 tools/cppcheck2sonar.py reports/cppcheck.xml > reports/cppcheck-sonar.json'
        sh 'cd gateway && pylint gateway --exit-zero --output-format=parseable > ../reports/pylint.txt'
        recordIssues tools: [cppCheck(pattern: 'reports/cppcheck.xml'), pyLint(pattern: 'reports/pylint.txt')],
                     qualityGates: [[threshold: 1, type: 'TOTAL_ERROR', unstable: false]]       // porte : 0 erreur statique
        stash name: 'static', includes: 'reports/**'
      }
    }

    // ---------- 4. TESTS -------------------------------------------------------------------
    stage('Tests') {
      parallel {
        stage('Unit tests firmware') {
          agent { dockerfile { filename 'ci/Dockerfile.build' } }
          steps { unstash 'src'; sh 'mkdir -p reports && make -C firmware test coverage'; stash name: 'rep-fw', includes: 'reports/*-fw.*' }
        }
        stage('Unit tests gateway') {
          agent { dockerfile { filename 'ci/Dockerfile.build' } }
          steps {
            unstash 'src'
            sh 'mkdir -p reports && cd gateway && pytest tests/unit --junitxml=../reports/junit-gw.xml --cov=gateway --cov-branch --cov-report=xml:../reports/coverage-gw.xml'
            stash name: 'rep-gw', includes: 'reports/*-gw.xml'
          }
        }
      }
    }

    stage('Test gates') {
      agent { dockerfile { filename 'ci/Dockerfile.build' } }
      steps {
        unstash 'src'; unstash 'rep-fw'; unstash 'rep-gw'
        junit testResults: 'reports/junit-*.xml', allowEmptyResults: false
        script { if (currentBuild.result == 'UNSTABLE') { error('Tests en échec : build bloqué') } }        // porte : 0 échec
        recordCoverage tools: [[parser: 'COBERTURA', pattern: 'reports/coverage-*.xml']],
            qualityGates: [[threshold: 85.0, metric: 'BRANCH', criticality: 'FAILURE']] // porte : branches >= 85 %
        sh 'python3 tools/traceability.py docs/requirements.md "reports/junit-*.xml" --fail-on-uncovered P1 > reports/traceability.md' // porte : P1 couvertes
        archiveArtifacts artifacts: 'reports/traceability.md, reports/coverage-fw.html', allowEmptyArchive: true
        stash name: 'tests', includes: 'reports/**'
      }
    }

    stage('Integration tests') {
      agent any                                                        // conteneur Jenkins : docker compose + pytest y sont installés (ci/Dockerfile.jenkins)
      steps {
        unstash 'src'
        sh 'docker compose -f ci/compose.test.yaml up -d --build --wait'
        sh "cd gateway && MQTT_HOST=${DOCKER_HOST_IP} pytest tests/integration --junitxml=../reports/junit-int.xml --timeout=180 -m 'not flaky_quarantine'"
      }
      post { always { sh 'docker compose -f ci/compose.test.yaml down -v'                       // nettoyage même en cas d'échec
                      junit testResults: 'reports/junit-int.xml', allowEmptyResults: true } }
    }

    // ---------- 5. PORTE QUALITE SONARQUBE --------------------------------------------------
    stage('Quality gate (SonarQube)') {
      agent { dockerfile { filename 'ci/Dockerfile.build'; args '--network ci' } }   // doit joindre http://sonarqube:9000
      steps {
        unstash 'src'; unstash 'static'; unstash 'tests'
        withSonarQubeEnv('sonar') { sh 'sonar-scanner -Dsonar.projectVersion=${VERSION}' }   // code + cppcheck + JUnit + couverture
        timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }         // porte : Quality Gate "TVD" Passed (webhook)
      }
    }

    // ---------- 6. PACKAGE -----------------------------------------------------------------
    stage('Package & publish') {
      when { anyOf { branch 'main'; buildingTag() } }
      agent { dockerfile { filename 'ci/Dockerfile.build'; args '--network ci' } }   // doit joindre http://nexus:8081
      steps {
        unstash 'src'
        sh '''
          make -C firmware cross && mkdir -p dist
          cp firmware/build/thermonode-core.elf dist/thermonode-fw-${VERSION}.elf
          arm-none-eabi-objcopy -O binary firmware/build/thermonode-core.elf dist/thermonode-fw-${VERSION}.bin
          cd gateway && pip3 install --break-system-packages -q build && python3 -m build --wheel -o ../dist . && cd ..
          cd dist && sha256sum * > SHA256SUMS && printf "version=%s\\ncommit=%s\\nbuild=%s\\ndate=%s\\nbuild_image=thermonode-build:1.0\\n" \
             "${VERSION}" "${GIT_COMMIT}" "${BUILD_NUMBER}" "$(date -u +%FT%TZ)" > MANIFEST
        '''
        archiveArtifacts artifacts: 'dist/*', fingerprint: true
        withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'U', passwordVariable: 'P')]) {
            sh 'for f in dist/*; do curl -fsS -u "$U:$P" --upload-file "$f" "${NEXUS}/${VERSION}/$(basename $f)"; done'
        }
      }
    }

    // ---------- 7. DEPLOIEMENT -------------------------------------------------------------
    stage('Deploy to staging') {
      when { branch 'main' }
      agent any
      steps {
        unstash 'src'
        sh 'docker build -t localhost:8082/thermonode/gateway:${VERSION} gateway'
        sh 'VERSION=${VERSION} docker compose -f deploy/staging.yaml up -d --wait'
        sh "cd gateway && GATEWAY_URL=http://${DOCKER_HOST_IP}:8001 MQTT_HOST=${DOCKER_HOST_IP} MQTT_PORT=1884 pytest tests/smoke --timeout=60"   // tests de fumée
      }
    }

    stage('Promote to pilot fleet') {
      when { buildingTag() }
      input { message "Déployer ${env.VERSION} sur la flotte pilote ?"; ok 'Déployer'; submitter 'qa-lead' }   // décision humaine = livraison continue
      agent any
      steps {
        unstash 'src'
        withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'U', passwordVariable: 'P')]) {
            sh 'python3 tools/ota_push.py --fleet pilot --version ${VERSION} --from ${NEXUS} --user "$U" --password "$P"'
        }
        archiveArtifacts artifacts: 'deploy/log/*.json'
      }
    }
  }

  post {
    failure { echo "Pipeline en échec : ${env.BUILD_URL}" }   // remplacer par mail / Slack selon la plateforme
  }
}
