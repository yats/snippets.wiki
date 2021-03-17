# Introduction 

# NgModel 

l'attribut ngModel utilisé à l'intérieur des balises des formulaires (input, select...) permet de lier un objet avec le formulaire. 
Angular créé une instance 'FormControl' et la lie le model (objet) avec le formulaire. 

Le 'FormControl' suit le comportement du formulaire et intercepte tout changement de ce dernier. 

ngModel peut être mapper dans un seul sens [] ou avec un double binding (banana binding) [()]

```
<div class="form-group">
    <label for="champTicketDelay" class="custom-input-label">Délai Ticket</label>
    <input *ngIf="ticketCreationService.newTicketBean.ticketCategory;else notEmptyDelaiTicket"
      id="champTicketDelay" class="form-control form-control-sm text-center"
      [(ngModel)]="ticketCreationService.newTicketBean.ticketCategory.processingTime" disabled />
    <ng-template #notEmptyDelaiTicket>
      <input id="champTicketDelay" class="form-control form-control-sm" disabled />
    </ng-template>
  </div>
</div>
```
* ngModel est surtout utilisé pour faire le doubleDataBinding (Dans un seul sens, le binding normal [] suffit
* Ne pas oublier de rajouter FormsModule

## Liens utiles 
[Documentation officielle](https://angular.io/api/forms/NgModel#description)   
[NgModel et Select](https://www.angularjswiki.com/angular/how-to-bind-a-select-element-to-object-in-angular/)

## NgModel & select

Pour lier l'élément selectionné dans une liste avec un objet il faut utiliser [ngValue]
Exemple : 

```
<select class="form-control form-control-sm" id="champSAP" (click)="_sapOnclick()"
                      (change)="_sapOnChange($event)" [(ngModel)]="carteMappingBean">
                      <option value="SAP_EMPTY"></option>
                      <option *ngFor="let carte of ticketService.listCarteMapping" [ngValue]="carte">
                        {{carte.carteDesc}}</option>
</select>
```

Pour renseigner la première valeur par défaut à null utiliser ngModel comme ceci : 

```
<select class="form-control form-control-sm" id="champGravite" (click)="graviteType_onClick()"
                    [(ngModel)]="ticketCreationService.newTicketBean.gravityType">
                    <option [ngValue]="null"></option>
                    <option *ngFor="let graviteType of ticketService.listGravityDataProvider" [ngValue]="graviteType">{{
                    graviteType.gravityTypeDesc }}</option>
                  </select>
```

Dans l'exemple ci-dessous, l'objet carteMappingBean est alimenté avec la valeur de l'itération carte à chaque fois qu'elle a changée, car c'est la valeur qui a été renseignée dans la balise [ngValue]

## NgModel & bouton radio 

Ci-dessous un exemple du ngModel avec le bouton radio. Le ngModel prend la valeur [value] du bouton radio selectionné 

```
                                <ng-template ngx-datatable-cell-template let-value="value" let-row="row">
                                    <div class="form-check-inline">
                                        <label class="form-check-label">
                                            <input type="radio" class="form-check-input" [value]="true"  [disabled]="!enableModification"
                                                [(ngModel)]="row.ticketSlaByTicketId.gtdSlaValid" (ngModelChange)="onchangeCheckRadio($event)"
                                                id="Valider" name="checkRadio">Valider
                                        </label>
                                    </div> 
                                    <div class="form-check-inline">
                                        <label class="form-check-label">
                                            <input type="radio" class="form-check-input" [value]="false"  [disabled]="!enableModification"
                                                [(ngModel)]="row.ticketSlaByTicketId.gtdSlaValid" (ngModelChange)="onchangeCheckRadio($event)"
                                                id="Annuler" name="checkRadio">Annuler
                                        </label>
                                    </div>
                                </ng-template>
                            </ngx-datatable-column>
```
# Structural directives 

## Liens utiles 
[Documentation officielle](https://angular.io/guide/structural-directives)
## NgContainer

NgContainer n'est pas une directive mais un conteneur mis à la disposition par Angular pour regrouper plusieurs éléments. Quel est l'intérêt ? 
Il arrive qu'on souhaite appliquer une directive à un regroupement d'éléments (un ngif par exemple), mais que ne souhaite pas rajouter un span ou div au risque de modifier la structure de la page. C'est là où ngContainer est à la rescousse. 

Exemple : 

Conditionally exclude a select option with ng-container

```
<div>
  Pick your favorite hero
  (<label><input type="checkbox" checked (change)="showSad = !showSad">show sad</label>)
</div>
<select [(ngModel)]="hero">
  <ng-container *ngFor="let h of heroes">
    <ng-container *ngIf="showSad || h.emotion !== 'sad'">
      <option [ngValue]="h">{{h.name}} ({{h.emotion}})</option>
    </ng-container>
  </ng-container>
</select>
```

# NgRouter 

## forRoot and forChild 



You can import this NgModule multiple times, once for each lazy-loaded bundle. However, only one Router service can be active. To ensure this, there are two ways to register routes when importing this module:

The forRoot() method creates an NgModule that contains all the directives, the given routes, and the Router service itself.

```typescript
@NgModule({
  imports: [RouterModule.forRoot(ROUTES)]
})
class MyNgModule {}
```

The forChild() method creates an NgModule that contains all the directives and the given routes, but does not include the Router service.

```typescript
@NgModule({
  imports: [RouterModule.forChild(ROUTES)]
})
class MyNgModule {}
```

