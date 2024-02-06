<div class="table-container">
    <button mat-raised-button color="primary" class="mat-icon-button" (click)="toggleFormulario()">
        <mat-icon>add</mat-icon>
        {{ mostrarFormulario ? 'Cancelar' : 'Novo' }}
      </button>
<table mat-table [dataSource]="selos" class="mat-elevation-z8">
    <!-- Nome da Coluna -->
    <ng-container matColumnDef="nome">
      <th mat-header-cell *matHeaderCellDef> Nome </th>
      <td mat-cell *matCellDef="let selo"> {{selo.nome}} </td>
    </ng-container>
  
    <!-- Ano da Coluna -->
    <ng-container matColumnDef="ano">
      <th mat-header-cell *matHeaderCellDef> Ano </th>
      <td mat-cell *matCellDef="let selo"> {{selo.ano}} </td>
    </ng-container>
  
    <!-- País da Coluna -->
    <ng-container matColumnDef="pais">
      <th mat-header-cell *matHeaderCellDef> País </th>
      <td mat-cell *matCellDef="let selo"> {{selo.pais}} </td>
    </ng-container>
  
    <!-- Descrição da Coluna -->
    <ng-container matColumnDef="descricao">
      <th mat-header-cell *matHeaderCellDef> Descrição </th>
      <td mat-cell *matCellDef="let selo"> {{selo.descricao}} </td>
    </ng-container>
  
    <!-- Ações da Coluna -->
    <ng-container matColumnDef="acoes">
      <th mat-header-cell *matHeaderCellDef> Ações </th>
      <td mat-cell *matCellDef="let selo">
        <button mat-icon-button color="primary" (click)="editarSelo(selo.id)">
            <mat-icon>edit</mat-icon>
          </button>
        <button mat-icon-button (click)="excluirSelo(selo)">
            <button mat-icon-button (click)="confirmarExclusao(selo)">
                <mat-icon>delete</mat-icon>
              </button>
        </button>
      </td>
    </ng-container>
  
    <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
<tr mat-row *matRowDef="let row; columns: displayedColumns;"></tr>
</table>
</div>

<!-- Formulário de entrada de dados (exemplo) -->
<div class="formulario" *ngIf="mostrarFormulario">
  <!-- Adicione aqui os campos do seu formulário -->
</div>