<div class="container">
    <form [formGroup]="seloForm" (ngSubmit)="salvarEdicao()" class="form">
      <!-- Campo oculto para o ID -->
      <input type="hidden" formControlName="id">
  
      <mat-form-field class="form-field">
        <mat-label>Nome</mat-label>
        <input matInput formControlName="nome">
      </mat-form-field>

      <mat-form-field class="form-field">
        <mat-label>Descrição</mat-label>
        <input matInput formControlName="descricao">
      </mat-form-field>
  
      <mat-form-field class="form-field">
        <mat-label>Pontuação Inicial</mat-label>
        <input matInput type="number" formControlName="pontuacaoInicial">
      </mat-form-field>
  
      <mat-form-field class="form-field">
        <mat-label>Pontuação Final</mat-label>
        <input matInput formControlName="pontuacaoFinal">
      </mat-form-field>
  
      <button mat-raised-button color="primary" type="submit" class="btn-cadastrar">Salvar</button>
      <button mat-button color="accent" (click)="voltarParaListagem()">Voltar</button>
    </form>
  </div>
  