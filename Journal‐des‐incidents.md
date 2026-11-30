<html>
<body>
<!--StartFragment--><h1 id="user-content-journal-des-incidents" data-line-start="1" data-line-end="1" dir="auto" class=""><b>Journal des Incidents</b></h1>
  <p data-line-start="3" data-line-end="3" dir="auto" class="">Ce journal documente de façon chronologique, factuelle et rigoureuse tous les incidents techniques, régressions détectées et anomalies rencontrées au cours du projet, ainsi que les démarches de diagnostic et les correctifs appliqués.</p>
  <hr style="width: 100%; height: 1px; border-width: medium; border-style: none; border-color: currentcolor; border-image: none;">
  <h2 id="user-content--modèle-de-consignation-dincident" data-line-start="7" data-line-end="7" dir="auto" class=""><b>📋 Modèle de consignation d'incident</b></h2>
  <p data-line-start="9" data-line-end="9" dir="auto" class="">Pour chaque nouvel incident constaté, compléter le format standard suivant :</p>
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  <div data-width-mode="column" class="group/md-table relative my-4 md-table-host"><div class="pointer-events-none sticky top-0 z-[5] -mb-8 flex h-8 items-start justify-end px-2"><div class="mt-2 transition-opacity pointer-events-auto can-hover:opacity-0 can-hover:pointer-events-none group-hover/md-table:opacity-100 group-hover/md-table:pointer-events-auto group-focus-within/md-table:opacity-100 group-focus-within/md-table:pointer-events-auto"></div></div><div class="w-full overflow-x-auto overflow-y-hidden md-table-scroll"><div data-md-table=":rfj:" class="agy-md-table relative w-fit min-w-full rounded-lg overflow-hidden border md-table-frame">
Champ | Description
-- | --
Date & Heure | Date et heure de détection de l'incident
Problème constaté | Symptôme visible, message d'erreur ou divergence de résultat
Impact | Gravité (Bloquant, Majeur, Mineur) et fonctionnalités touchées
Diagnostic | Analyse technique de la cause racine et méthode d'investigation (git bisect, traces d'erreur...)
Commandes Git utilisées | Commandes exécutées pour localiser, isoler et corriger le défaut
Correctif apporté | Description de la modification de code apportée et tests de non-régression ajoutés
Version publiée | Tag de version intégrant le correctif (ex: v1.0.1)

</div></div></div><!--EndFragment-->
</body>
</html>