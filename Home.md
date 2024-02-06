<div class="table-container">
  <button mat-raised-button color="primary" class="mat-icon-button" (click)="toggleFormulario()">      
      Novo
    </button>
<table mat-table [dataSource]="selos" class="mat-elevation-z8">
  
  <ng-container matColumnDef="nome">
    <th mat-header-cell *matHeaderCellDef> Nome </th>
    <td mat-cell *matCellDef="let selo"> {{selo.nome}} </td>
  </ng-container>
  
  <ng-container matColumnDef="descricao">
    <th mat-header-cell *matHeaderCellDef> Descrição </th>
    <td mat-cell *matCellDef="let selo"> {{selo.descricao}} </td>
  </ng-container>

  <ng-container matColumnDef="pontuacaoInicial">
    <th mat-header-cell *matHeaderCellDef> Pontuação Inicial </th>
    <td mat-cell *matCellDef="let selo"> {{selo.pontuacaoInicial}} </td>
  </ng-container>

  <ng-container matColumnDef="pontuacaoFinal">
    <th mat-header-cell *matHeaderCellDef> Pontuação Final </th>
    <td mat-cell *matCellDef="let selo"> {{selo.pontuacaoFinal}} </td>
  </ng-container>

  
  <ng-container matColumnDef="acoes">
    <th mat-header-cell *matHeaderCellDef> Ações </th>
    <td mat-cell *matCellDef="let selo">
      <button mat-icon-button color="primary" (click)="editarSelo(selo.id)">
          <mat-icon>editar</mat-icon>
        </button>      
    </td>
  </ng-container>

  <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
<tr mat-row *matRowDef="let row; columns: displayedColumns;"></tr>
</table>
</div>

