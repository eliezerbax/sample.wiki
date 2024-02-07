import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Selo } from '../models/selo';
import { ActivatedRoute, Router } from '@angular/router'; // Importe o Router aqui
import { SelosService } from '../selos.service';

@Component({
  selector: 'app-selo-form',
  templateUrl: './selo-form.component.html',
  styleUrls: ['./selo-form.component.scss']
})
export class SeloFormComponent implements OnInit {
  selo: Selo = { id: 0, nome: '', descricao: '', pontuacaoInicial: 0, pontuacaoFinal: 0 };
  seloForm!: FormGroup; 

  constructor(
    private route: ActivatedRoute, 
    private router: Router, 
    private selosService: SelosService, 
    private formBuilder: FormBuilder
  ) { }

  ngOnInit(): void {
    this.seloForm = this.formBuilder.group({
      id: [this.selo.id],
      nome: [this.selo.nome, Validators.required], 
      descricao: [this.selo.descricao],
      pontuacaoInicial: [this.selo.pontuacaoInicial, Validators.required], 
      pontuacaoFinal: [this.selo.pontuacaoFinal, Validators.required] 
    });
  }

  onSubmit(): void {
    const seloForm = this.seloForm;
  
    if (seloForm) {
      const novoSelo: Selo = {
        id: 0,
        nome: seloForm.get('nome')?.value || '',        
        descricao: seloForm.get('descricao')?.value || '',
        pontuacaoInicial: seloForm.get('pontuacaoInicial')?.value || 0, 
        pontuacaoFinal: seloForm.get('pontuacaoInicial')?.value || '',
      };
    } else {
      console.error('this.seloForm is null');
    }
  }

  voltarParaListagem() {
    this.router.navigate(['/']); 
  }
}
